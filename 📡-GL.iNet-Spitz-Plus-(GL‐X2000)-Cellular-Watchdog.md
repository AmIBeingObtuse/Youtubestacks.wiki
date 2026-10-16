# 📡 GL.iNet Spitz Plus (GL-X2000) Cellular Watchdog

## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**

> 🛠️ A tiny cron script that fixes a GL-X2000 bug: after the carrier resets the mobile data session, the router keeps using a **stale IP** for up to **2 hours** with no internet.

![platform](https://img.shields.io/badge/device-GL--X2000%20Spitz%20Plus-blue) ![firmware](https://img.shields.io/badge/tested-firmware%204.10.0-green) ![shell](https://img.shields.io/badge/shell-BusyBox%20ash-lightgrey)

---

## 🤔 The problem

Many mobile networks end your data session on a timer. On my UK carrier it happens every **6½ hours** like clockwork. That part is normal: the modem reconnects within about a second and gets a **new IP address**.

The bug is what happens next. On the GL-X2000 (seen on firmware 4.10.0):

1. 🔁 The modem manager (`qcm`) re-dials and gets a new IP.
2. 🙈 Nothing tells the router. Its DHCP client keeps the **old** IP.
3. 📭 The router keeps trying to renew the old lease with a server that no longer answers.
4. ⏳ Only when the 2-hour lease expires does it ask again and get the new IP.

For **1–2 hours after every reset**, the router looks connected but nothing gets through. With a 6½-hour reset cycle that's **about 25% of the time**.

> 💥 If you use the Spitz as a **failover WAN** (behind a Firewalla, OPNsense, pfSense or similar), your backup internet can be dead exactly when your main line drops. That's how I found it: my fibre failed at 01:28, and the Spitz had been silently dead since 00:03.

---

## 🔍 Do I have this problem?

Check your system log over SSH:

```sh
logread | grep -E "udhcpc|lease lost|DISCONNECTED"
```

🚩 **The pattern to look for:**

```text
udhcpc: sending renew to server 10.x.x.x      <- repeats with no reply
udhcpc: sending renew to server 10.x.x.x
udhcpc: lease lost, entering init state
udhcpc: lease of 10.y.y.y obtained ...        <- a DIFFERENT IP, instantly
```

You'll often see it about every 6½ hours (your carrier's timer may differ).

🔬 **Spot-check at any time.** Compare the modem's IP with the router's:

- Admin panel → Cellular → ⚙️ → **AT Command** → `AT+CGPADDR=1`
- SSH: `ip -4 addr show wwan0_1`

❗ If the two addresses differ, you're in a dead window.

> 💡 Another clue: if your firewall's connectivity checks on the Spitz WAN keep showing it "down" for long stretches, this is probably why. Don't turn those checks off; they're telling the truth.

---

## ✨ What the watchdog does

Every minute, cron runs a small script that:

1. 🏓 **Pings** `1.1.1.1` (then `9.9.9.9`, `8.8.8.8`) **out of the cellular interface**, using whatever IP the router currently has.
2. ✅ **If it gets a reply:** exits silently.
3. ⚠️ **After 2 failed minutes:** tells the DHCP client to **release** the old lease and **ask again from scratch**. The modem answers immediately with the new IP. This is exactly what the router does by itself when the lease expires, just ~2 minutes after the reset instead of up to 2 hours.
4. 🔄 **After 5 failed minutes:** re-dials the whole cellular connection (same as Disconnect → Connect in the UI).
5. ♻️ **After 10 minutes:** resets its counter and repeats while still down. It **never reboots** the router.

| ⏱️ Minutes after first failed check | 🔧 Action |
| --- | --- |
| 1 | Log "no reply" (ignores a single dropped ping) |
| 2 | DHCP release + rediscover → new IP in seconds ✅ |
| 5 | Re-dial the cellular connection |
| 10 | Reset the counter, repeat while dead |

📉 **Result:** each reset costs ~2–3 minutes of downtime instead of 1–2 hours.
📶 **Data use:** one ping a minute ≈ **7 MB/month**.

---

## 📋 Before you install

- [ ] 🔐 SSH access to the router (`ssh root@<router-ip>`, password = admin password)
- [ ] 🔢 **Set IP type to IPv4** if your SIM/APN doesn't support IPv6. With IPv4/IPv6 on an IPv4-only APN, the modem retries IPv6 every 60 s forever, floods the log (it then only holds ~1 hour), and has been linked to the modem locking up.
- [ ] 🏷️ **Check your interface names** (they may differ on other models or firmware):

```sh
ip -4 addr show wwan0_1                 # should show your cellular IP
uci show network | grep "proto='qcm'"   # e.g. network.modem_2_1_s1.proto='qcm'
```

If yours differ, edit `DEV` and `PARENT` at the top of the script.

---

## 🚀 Install (one paste)

SSH into the router and paste this whole block. It writes the script to `/usr/bin/cell-watchdog.sh`, makes it executable, runs it every minute from cron, starts cron, and keeps the script across firmware upgrades (with **Keep Settings**). Safe to paste twice.

```sh
cat > /usr/bin/cell-watchdog.sh <<'EOF'
#!/bin/sh
# cell-watchdog.sh - GL-X2000 (Spitz Plus) cellular watchdog
#
# Fixes: when the carrier resets the mobile data session, qcm re-dials in ~1 s and the
# modem gets a NEW IP, but the router's DHCP client on wwan0_1 (interface modem_2_1_s1_4)
# keeps the OLD lease until it expires - up to 2 hours of black-holed traffic.
# This probes through the cellular interface every minute and, after 2 misses, forces a
# DHCP release + fresh DISCOVER (what the router does on its own when the lease expires).
# If that doesn't help, it re-dials the cellular session.
#
# Install:  /usr/bin/cell-watchdog.sh  +  cron "* * * * * /usr/bin/cell-watchdog.sh"
# Logs:     logread -e cell-watchdog

DEV="wwan0_1"                       # cellular data interface (check: ip -4 addr show wwan0_1)
PARENT="modem_2_1_s1"               # netifd qcm interface for SIM slot 1
PIDFILE="/var/run/udhcpc-${DEV}.pid"
TARGETS="1.1.1.1 9.9.9.9 8.8.8.8"
STATE="/tmp/cell-watchdog.count"
TAG="cell-watchdog"

# Healthy if any target answers through the cellular interface
for t in $TARGETS; do
    if ping -q -c 1 -W 3 -I "$DEV" "$t" >/dev/null 2>&1; then
        [ -f "$STATE" ] && logger -t "$TAG" "cellular OK again via $DEV"
        rm -f "$STATE"
        exit 0
    fi
done

n=$(cat "$STATE" 2>/dev/null)
n=$(( ${n:-0} + 1 ))
echo "$n" > "$STATE"
ip4=$(ip -4 addr show dev "$DEV" 2>/dev/null | awk '/inet /{print $2; exit}')
logger -t "$TAG" "no reply via $DEV (miss $n, ip ${ip4:-none})"

case "$n" in
    2)    # 2 misses in a row: assume a stale lease -> release + fresh DISCOVER
        pid=$(cat "$PIDFILE" 2>/dev/null)
        if [ -n "$pid" ] && kill -0 "$pid" 2>/dev/null; then
            logger -t "$TAG" "forcing DHCP release/rediscover on $DEV (udhcpc $pid)"
            kill -USR2 "$pid"
            sleep 2
            kill -USR1 "$pid"
        else
            logger -t "$TAG" "no udhcpc for $DEV, re-dialling $PARENT"
            ifup "$PARENT"
        fi
        ;;
    5)    # still dead 3 minutes later: full re-dial of the cellular session
        logger -t "$TAG" "still no reply, re-dialling $PARENT"
        ifup "$PARENT"
        ;;
    10)    # still dead: start the cycle again (never reboots, never loops faster than this)
        echo 0 > "$STATE"
        ;;
esac
exit 0
EOF
chmod +x /usr/bin/cell-watchdog.sh
grep -q cell-watchdog /etc/crontabs/root 2>/dev/null || echo '* * * * * /usr/bin/cell-watchdog.sh' >> /etc/crontabs/root
/etc/init.d/cron enable && /etc/init.d/cron restart
grep -q cell-watchdog /etc/sysupgrade.conf 2>/dev/null || echo '/usr/bin/cell-watchdog.sh' >> /etc/sysupgrade.conf
```

<details>
<summary>📁 Prefer copying the file?</summary>

File link:
https://github.com/AmIBeingObtuse/Youtubestacks/blob/6f4c0f655a85598586b0deb1d512e5fd45dc2234/cell-watchdog.sh

```sh
scp -O cell-watchdog.sh root@<router-ip>:/usr/bin/
```

- `-O` is needed because the router's SSH server (Dropbear) has no SFTP.
- From Windows, fix line endings on the router first: `sed -i 's/\r$//' /usr/bin/cell-watchdog.sh`
- Then run the last four lines of the install block (`chmod` through `sysupgrade.conf`).

</details>

---

## ✅ Check it's running

```sh
ls -l /usr/bin/cell-watchdog.sh          # exists and is executable
crontab -l                               # shows the every-minute line
/usr/bin/cell-watchdog.sh; echo $?       # prints only 0 while cellular works
```

🧪 **Prove cron is running it (zero disruption).** Fake one earlier miss; the next run should report a recovery:

```sh
echo 1 > /tmp/cell-watchdog.count
sleep 65; logread -e cell-watchdog | tail -1
# -> cellular OK again via wwan0_1
```

---

## 🧪 Test the fix path

⚡ **Quick test** (causes a few seconds' cellular blip). Run it while your main internet is up:

```sh
sed -e 's/^TARGETS=.*/TARGETS="192.0.2.1"/' \
    -e 's#^STATE=.*#STATE="/tmp/wd-test.count"#' \
    /usr/bin/cell-watchdog.sh > /tmp/wd-test.sh
sh /tmp/wd-test.sh; sh /tmp/wd-test.sh   # 2 misses -> DHCP release/rediscover
logread -e cell-watchdog | tail -3
rm -f /tmp/wd-test.sh /tmp/wd-test.count
```

`192.0.2.1` is a reserved documentation address that never answers.

🕰️ **Real-world test.** If your carrier resets on a timer, the next reset comes that long after the last re-dial. Find when the modem last re-dialled:

```sh
u=$(ifstatus modem_2_1_s1 | jsonfilter -e '@.uptime'); t=$(( $(date +%s) - u ))
echo "last re-dial $(date -d @$t +%H:%M), next reset ~$(date -d @$(( t + (u/23400+1)*23400 )) '+%a %H:%M')"
```

(`23400` = 6½ hours in seconds; change it to your carrier's timer.)

Then check a few minutes after that time. Here's a real run from my router:

```text
22:12:09 cell-watchdog: no reply via wwan0_1 (miss 1, ip 10.x.x.x/27)
22:13:09 cell-watchdog: no reply via wwan0_1 (miss 2, ip 10.x.x.x/27)
22:13:09 cell-watchdog: forcing DHCP release/rediscover on wwan0_1 (udhcpc 32587)
22:14:00 cell-watchdog: cellular OK again via wwan0_1
```

🎉 Back online about 2 minutes after the reset, confirmed by the firewall's own WAN checks.

---

## ⏩ Optional: check every 30 seconds

Cron's minimum is one minute; a second staggered line halves every step (~14 MB/month):

```sh
echo '* * * * * sleep 30; /usr/bin/cell-watchdog.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

---

## 🧯 Troubleshooting

| 😕 Symptom | 🛠️ Fix |
| --- | --- |
| `/bin/sh^M: bad interpreter` | Windows line endings: `sed -i 's/\r$//' /usr/bin/cell-watchdog.sh` |
| `scp` fails: "subsystem request failed" | Use `scp -O` |
| Logs "no udhcpc for wwan0_1" every time | Interface names differ: fix `DEV` / `PARENT` |
| Never logs anything | Normal while healthy. Run the cron proof above |
| Log only holds ~1 hour, full of `trying to get ipv6 address` | Set IP type to IPv4 |
| Re-dials every 10 min and never recovers | Real signal/SIM problem. Check signal and `AT+QENG="servingcell"` |
| Gone after a firmware upgrade | Upgrade with **Keep Settings**, or re-paste the install block |

---

## 🗑️ Uninstall

```sh
sed -i '/cell-watchdog/d' /etc/crontabs/root
/etc/init.d/cron restart
sed -i '/cell-watchdog/d' /etc/sysupgrade.conf
rm -f /usr/bin/cell-watchdog.sh /tmp/cell-watchdog.count
```

---

## 🐛 Report the bug

I have reported this to support. If it still isn't fixed report it yourself... This is a workaround, not a fix. The router should refresh its IP straight after any re-dial that changes it. If you're affected, report it to GL.iNet support or the [GL.iNet forum](https://forum.gl-inet.com/) with your firmware version and the `udhcpc` log pattern above, so it gets fixed properly.

---

## 📚 References

- [GL.iNet docs: Multi-WAN and Detection Mode](https://docs.gl-inet.com/router/en/4/interface_guide/multi-wan/)
- [GL.iNet docs: Cellular settings (firmware 4.10)](https://docs.gl-inet.com/router/en/4/interface_guide/internet_cellular_v4.10/)
- [GL forum: Cellular connection dropping on GL-X2000 Spitz Plus](https://forum.gl-inet.com/t/cellular-connection-dropping-on-gl-x2000-spitz-plus/67892)
- [GL forum: GL-X2000 qcm never redials after carrier bearer loss](https://forum.gl-inet.com/t/gl-x2000-qcm-never-redials-after-carrier-bearer-loss-err-110-loop-interface-loses-ipv4-check-ip-cannot-recover-still-present-on-4-7-13-with-ipv4-only-patch-applied/70896)

---

⚠️ **Disclaimer:** Use at your own risk. Tested on a GL-X2000 Spitz Plus running firmware 4.10.0. Other models and firmware versions may need different interface names.