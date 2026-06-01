## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos


***

# 🚀 Exposing True WireGuard Client IPs: GL.iNet Brume 3 to Firewalla & NPM

By default, the GL.iNet Brume 3 (GL-MT5000) acts as an edge router and masquerades (NATs) all incoming WireGuard VPN traffic. When sitting behind a primary router/firewall, this results in all VPN traffic appearing as the Brume's local LAN IP (e.g., `192.168.1.242`) rather than the true VPN client IP (e.g., `10.23.0.2`). 

This guide details how to disable NAT on the Brume 3, set up static routing on a Firewalla Gold SE, and configure Nginx Proxy Manager (NPM) to recognize and allow the true WireGuard IPs.

Why did I do this? I wanted increased Wireguard vpn speeds of up to 1.1Gbps and free up the processing power of my firewalla gold se.

## 📋 Prerequisites
* **Primary Router/Firewall:** Firewalla Gold SE (handling local DHCP/DNS) - [https://firewalla.com/?rfsn=7967250.640af7](https://firewalla.com/?rfsn=7967250.640af7)
* **VPN Gateway:** GL.iNet Brume 3 GL-MT5000 running WireGuard Server - [https://link.gl-inet.com/mt5000-kltechvideos-amazonuk-260317](https://link.gl-inet.com/mt5000-kltechvideos-amazonuk-260317)
* **Reverse Proxy:** Nginx Proxy Manager Plus - [https://github.com/ZoeyVid/NPMplus](https://github.com/ZoeyVid/NPMplus)

---

## 🚪 Step 1: Port Forwarding WireGuard on Firewalla
Before doing anything else, external traffic needs a path to reach the Brume 3. It is highly recommended to use a custom port on the Brume 3 (e.g., `51920`) to avoid conflicting with Firewalla's native WireGuard server (which defaults to `51820`).

1. Open the **Firewalla App**.
2. Navigate to **Network** -> **NAT Settings** -> **Port Forwarding**.
3. Tap **Add port forwarding** and configure the following:
   * **Service:** Name it something recognizable (e.g., `Brume3WG`)
   * **Protocol:** `UDP`
   * **External Port -> Interface:** `All WANS`
   * **External Port -> Port:** `51920` *(or your chosen custom port)*
   * **Internal Port -> Device:** Select the `Brume 3` from your list
   * **Internal Port -> Port:** `51920`
   * **Ingress Firewall (Optional):** Allow a single source region or IP if you want to restrict connections to specific countries or static IPs.
4. **Save** the rule.

---

## 🗺️ Step 2: Configure Static Routing on Firewalla
The primary firewall must know how to route return traffic back to the WireGuard subnet.

1. Open the **Firewalla App**.
2. Navigate to **Routes** -> **Add Route**
3. **Matching:** `10.23.0.0/24` *(Adjust to match your specific WireGuard subnet on Brume 3)*.
4. **On:** `All Devices`
5. **Interface:** `LAN1` *(or whatever your Brume 3 network is on)*.
6. **Next Hop:** The IP address of the Brume 3 (in my case this was `192.168.1.242`).
7. **Save** the route.

---

## 🔓 Step 3: Disable Masquerading (NAT) on the Brume 3
With the return route established, you can safely stop the Brume 3 from hiding the client IPs. This can be done via the LuCI web interface or SSH.

### Option A: via LuCI (Web Interface)
1. Log into the GL.iNet admin panel and navigate to **System** -> **Advanced Settings** -> **LuCI**.
2. Go to **Network** -> **Firewall**.
3. Scroll down to the **Zones** section.
4. Locate the **wan=>Reject** zone.
5. Uncheck the box in the **Masquerading** column.
6. Click **Save & Apply**.

### Option B: via SSH (Command Line)
1. SSH into the Brume 3: `ssh root@192.168.1.242`
2. Edit the firewall configuration: `vi /etc/config/firewall`
3. Locate the `config zone` block for `wan`.
4. Change `option masq '1'` to `option masq '0'`:
   ```text
   config zone
           option name 'wan'
           list network 'wan'
           list network 'wan6'
           option input 'REJECT'
           option output 'ACCEPT'
           option forward 'REJECT'
           option masq '0'
           option mtu_fix '1'
   ```
5. Restart the firewall: `/etc/init.d/firewall restart`

---

## 🛡️ Step 4: Update Nginx Proxy Manager Access Lists
Because NPM is now receiving requests from the actual WireGuard IP (`10.23.0.x`) instead of the local LAN IP, any strict Access Lists will block the traffic with a `403 Forbidden` error.

1. Log into the **Nginx Proxy Manager Plus (or your Reverse Proxy)** dashboard.
2. Navigate to **Access Lists**.
3. Edit the Access List applied to your internal services.
4. Under the **Access** tab, add a new rule to allow your VPN traffic:
   * **IP Address:** `10.23.0.2` *(or `10.23.0.0/24` to allow the whole VPN subnet)*
   * **Directive:** `Allow`
5. Click **Save**.

---

## 🌐 Step 5: Enable Internet Access via Firewalla NAT
Because we bypassed the Brume 3's NAT, the Firewalla needs to know it is allowed to NAT this "foreign" subnet out to the wider internet. Otherwise, your VPN clients will only have local network access!

1. Open the **Firewalla App**.
2. Navigate to **Network** -> **NAT Settings** -> **Source Networks**.
3. Tap **Add Source Network**.
4. Enter your WireGuard subnet: `10.23.0.0/24` *(You can confirm your exact subnet in the Brume UI under VPN > Wireguard Server > Tunnel Address).*
5. Save your settings.

---

## 🎉 Verification
Connect a client to your WireGuard VPN and access a service routed through NPM. Check your Nginx Proxy Manager proxy host logs or your application logs (like Nextcloud or Emby). You will now see the true `10.23.0.x` IP address making the request, ensuring accurate logging and security auditing!

If this is not working as it did for me, then you most certainly have a rule on the Firewalla blocking this. You will need to create an allow rule from the WireGuard IP to the service or network on your Firewalla setup.

***