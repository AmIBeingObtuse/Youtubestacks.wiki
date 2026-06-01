## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 🌙 Nightly Ubuntu Server Health Report for Discord

***Image below of the report!***

This guide walks you through setting up an automated Bash script that monitors the health of your Ubuntu server and sends a daily summary directly to a Discord channel via webhooks. 📈

This script is particularly tailored for setups using software RAID (`mdadm`), Btrfs/Ext4 file systems, and NVMe drives, providing a comprehensive snapshot of your system's health, thermals, and security status. 🖥️🛡️

## 🧰 Prerequisites

Before setting up the script, ensure your server has the necessary command-line tools installed. You can install any missing packages using `apt`:

```bash
sudo apt update
sudo apt install jq curl lm-sensors mdadm btrfs-progs
```

*(Note: If you haven't used `lm-sensors` before, you may need to run `sudo sensors-detect` to allow your system to read motherboard and CPU temperatures.)* 🌡️

## 🔗 Step 1: Create a Discord Webhook

To send messages to Discord, you need a Webhook URL for your target channel.

1.  In Discord, go to the channel where you want the reports to appear. 💬
2.  Click the **Edit Channel** (gear icon) \> **Integrations** \> **Webhooks** \> **New Webhook**. ⚙️
3.  Name the webhook (e.g., "NAS Monitor") and copy the **Webhook URL**. 📋
4.  🚨 **Important:** The URL format looks like this: `[https://discord.com/api/webhooks/CHANNEL_ID/TOKEN](https://discord.com/api/webhooks/CHANNEL_ID/TOKEN)`. When pasting this into the script configuration below, make sure you are swapping in your actual `CHANNEL_ID` and `TOKEN` where it says `redacted/redacted`.

## 📜 Step 2: The Script

Create a new file on your server, for example, `/usr/local/bin/discord-health-report.sh`:

```bash
sudo nano /usr/local/bin/discord-health-report.sh
```

Paste the following code into the file:

```bash
#!/bin/bash

# --- CONFIGURATION ---
WEBHOOK_URL="https://discord.com/api/webhooks/redacted/redacted"
SERVER_NAME=$(hostname)
IP_ADDR=$(hostname -I | awk '{print $1}')
MAIN_POOL="/mnt/main_storage"
NVME_POOL="/mnt/nvme_storage"

# --- DATA GATHERING ---

# 1. System Info & Performance
UPTIME=$(uptime -p)
LOAD=$(uptime | awk -F'load average:' '{ print $2 }')
RAM_USAGE=$(free -h | awk '/^Mem:/ {print $3 " / " $2}')
STORAGE_DETAILS=$(df -h | grep "^/dev/" | awk '{print "• " $6 ": " $3 " / " $2 " (" $5 ")"}')

# 2. Thermal Stats (CPU, Mobo, Drives)
TEMP_CPU=$(sensors | grep "Package id 0:" | awk '{print $4}')
TEMP_MOBO=$(sensors | grep -iE -m 1 "(board|acpitz|composite)" | awk '{print $2}')
TEMP_DRIVES=$(sensors | grep -E "^(sd[a-z]|nvme|Composite)" | awk '{print "• " $1 " " $2 " " $3}')
THERMAL_BLOCK="**CPU:** ${TEMP_CPU:-N/A}\n**Mobo:** ${TEMP_MOBO:-N/A}\n**Drives:**\n$TEMP_DRIVES"

# 3. METADATA SYNC: Main-Storage (RAID 5)
# Monitoring the "Reddit Problem": Comparing Event counts on sda, sdc, sdd
EV_A=$(sudo mdadm --examine /dev/sda | grep -i "Events" | awk '{print $3}')
EV_C=$(sudo mdadm --examine /dev/sdc | grep -i "Events" | awk '{print $3}')
EV_D=$(sudo mdadm --examine /dev/sdd | grep -i "Events" | awk '{print $3}')

if [ "$EV_A" -eq "$EV_C" ] && [ "$EV_C" -eq "$EV_D" ]; then
    META_MAIN="✅ Sync OK ($EV_A)"
    META_COLOR="GREEN"
else
    META_MAIN="⚠️ MISMATCH: A:$EV_A C:$EV_C D:$EV_D"
    META_COLOR="RED"
fi

# 4. RAID 0 STATUS: NVME-Storage
# Since RAID 0 has no "Events", we just verify both drives are 'active sync'
NVME_CHECK=$(sudo mdadm --detail /dev/md/NVME-Storage | grep "active sync" | wc -l)
if [ "$NVME_CHECK" -eq "2" ]; then
    META_NVME="✅ Both Drives Active"
else
    META_NVME="⚠️ DRIVE MISSING (RAID 0 CRITICAL)"
    META_COLOR="RED"
fi

# 5. FILESYSTEM HEALTH
# Btrfs Check for Main-Storage (Checksum/IO errors)
BTRFS_ERR=$(sudo btrfs device stats "$MAIN_POOL" | awk '{sum+=$2} END {print sum}')
if [ "$BTRFS_ERR" -eq "0" ]; then BTRFS_S="✅ Clean"; else BTRFS_S="⚠️ $BTRFS_ERR Errors"; META_COLOR="RED"; fi

# Ext4 Check for NVMe-Storage
if tune2fs -l /dev/md/NVME-Storage | grep -q "Filesystem state:.*clean"; then FS_NVME="✅ Clean"; else FS_NVME="⚠️ Error"; META_COLOR="RED"; fi

# 6. GENERAL RAID STATUS
RAID_INFO=$(awk '/^md/ {printf "• %s: %s (%s)\n", $1, $3, $4}' /proc/mdstat)
if grep -q "blocks.*_.*]" /proc/mdstat; then RAID_H="⚠️ DEGRADED"; META_COLOR="RED"; else RAID_H="✅ Healthy"; fi

# 7. LOGINS & UPDATES
UPDATE_COUNT=$(apt-get -s upgrade | grep -P '^\d+ upgraded' | cut -d" " -f1)
REBOOT_S=$( [ -f /var/run/reboot-required ] && echo "⚠️ REBOOT REQUIRED" || echo "No Reboot Required" )
RECENT_LOGINS=$(last -a --since yesterday | grep -vE "(wtmp|reboot|^$)" | head -n 5 | awk '{print $1 " (" $(NF) ")"}')

# --- FINAL PAYLOAD ---
[ "$META_COLOR" == "RED" ] && FINAL_COLOR=16711680 || FINAL_COLOR=5814783

JSON_PAYLOAD=$(jq -n \
    --arg title "Daily Server Report: $SERVER_NAME" --arg color "$FINAL_COLOR" \
    --arg raidh "$RAID_H" --arg btrfs "$BTRFS_S" --arg meta_m "$META_MAIN" --arg meta_n "$META_NVME" \
    --arg raidinfo "$RAID_INFO" --arg storage "$STORAGE_DETAILS" --arg thermals "$THERMAL_BLOCK" \
    --arg ram "$RAM_USAGE" --arg uptime "$UPTIME" --arg load "$LOAD" \
    --arg updates "$UPDATE_COUNT" --arg reboot "$REBOOT_S" --arg logins "$RECENT_LOGINS" \
    '{
        username: "NAS Monitor",
        embeds: [{
            title: $title, color: ($color | tonumber),
            fields: [
                {name: "🚨 RAID Health", value: $raidh, inline: true},
                {name: "🛡️ Btrfs (Main)", value: $btrfs, inline: true},
                {name: "🔗 Main Sync", value: $meta_m, inline: true},
                {name: "⚡ NVMe Status", value: $meta_n, inline: true},
                {name: "💽 Array Details", value: ("```\n" + $raidinfo + "\n```"), inline: false},
                {name: "💾 Storage", value: ("```\n" + $storage + "\n```"), inline: false},
                {name: "🌡️ Thermals", value: $thermals, inline: true},
                {name: "🧠 RAM", value: $ram, inline: true},
                {name: "⏳ Uptime", value: $uptime, inline: true},
                {name: "⚙️ Load", value: $load, inline: true},
                {name: "📦 Updates", value: $updates, inline: true},
                {name: "🛡️ Security", value: $reboot, inline: true},
                {name: "🔑 Logins", value: ("```\n" + $logins + "\n```"), inline: false}
            ],
            footer: {text: ("Report generated at " + (now | strftime("%Y-%m-%d %H:%M:%S")))}
        }]
    }')

curl -H "Content-Type: application/json" -d "$JSON_PAYLOAD" "$WEBHOOK_URL"
```

## 🛠️ Step 3: Customization & Permissions

Before running the script, review the following hardware-specific variables and adjust them to match your setup:
*   `MAIN_POOL` and `NVME_POOL` variables in the configuration block. 🗄️
*   The `/dev/sda`, `sdc`, `sdd` mappings in Section 3 (Metadata Sync). 🔄
*   The `/dev/md/NVME-Storage` paths in Sections 4 and 5. ⚡

Once configured, make the script executable:

```bash
sudo chmod +x /usr/local/bin/discord-health-report.sh
```

## ⏱️ Step 4: Automate with Cron

To have this report sent nightly, add it to your root crontab. 📅

1. Open the crontab editor:
   ```bash
   sudo crontab -e
   ```
2. Add a line at the bottom to schedule the script. For example, to run it every night at 11:30 PM, use:
   ```bash
   30 23 * * * /usr/local/bin/discord-health-report.sh
   ```
3. Save and exit. Your server will now automatically report its status to your Discord channel every night! 🎉

***

![Screenshot_20260321_113621_Discord](https://github.com/user-attachments/assets/7496fc9f-57a2-4a06-b9d6-043a2da24dbe)
