## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**

# Firewalla Cascaded VPN Guide 🛡️

This configuration allows you to connect to your home network via **WireGuard** and then "cascade" that traffic out through a **Third-Party VPN** (like NordVPN). 

### 💡 The Benefit
*   **High Speed:** Access home services like **Immich**, **Vaultwarden**, or your NAS at full local speeds.
*   **Privacy:** All your external internet browsing is masked by your NordVPN IP.
*   **No Bottlenecks:** You aren't routing your local file access through a remote VPN server.

---

### 🗺️ Network Flow
**Remote Device** (Phone/Laptop) → **WireGuard Tunnel** → **Firewalla (Home)** → **NordVPN Tunnel** → **Internet**

---

### 🛠️ Configuration Steps

#### 1. Setup the VPN Server (Your Entry Point)
First, create the "door" into your network.
*   Go to **VPN Server** in the Firewalla app.
*   Select **WireGuard** and toggle it on.
*   Create a client profile (e.g., "iPhone External").
*   Install the WireGuard app on your device and import this profile.
*   **Verify:** Ensure you can connect and access your home dashboard while on LTE/5G.

#### 2. Setup the VPN Client (Your Exit Point)
Now, set up the "privacy tunnel" for your internet traffic.
*   Go to **VPN Client** > **Add VPN Connection**.
*   Choose **Third-Party VPN** and sign in to NordVPN (or your preferred provider).
*   **Pro Tip:** Create a **VPN Group** with multiple servers. This creates a "pool" so Firewalla can automatically switch servers if one goes down.

#### 3. Connect the Two (The "Cascade")
This is where the magic happens. You need to tell Firewalla to route your incoming VPN users through the outgoing VPN tunnel.
*   Open your **VPN Client** settings and select the NordVPN profile/group you just made.
*   Tap on **Apply To**.
*   Scroll down to the **VPN Devices** section.
*   Select the **WireGuard devices** you created in Step 1.
*   Save the changes.

---

### 🚀 Pro Tips for Power Users

**The "Clean" Backup Profile** 🔄
I recommend creating two separate WireGuard profiles in your Firewalla VPN Server settings:
1.  **Privacy Profile:** Routed through Nord (follow Step 3 above).
2.  **Direct Profile:** NOT selected in the "Apply To" list for Nord. 

Use the **Direct Profile** when you need maximum raw speed or when a website (like a bank) blocks known VPN IP addresses.

**Kill Switch Protection** 🔒
Because Firewalla manages the routing, if your NordVPN connection drops, the "Kill Switch" feature in the Firewalla VPN Client settings will prevent your home IP from leaking to the internet.

---

**Summary of Access:**
*   **Local IPs (192.168.x.x):** Accessible at full speed via WireGuard.
*   **Public Websites:** Seen as coming from a NordVPN server.