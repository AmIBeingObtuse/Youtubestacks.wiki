## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 🌐 Configuring NordVPN Proxy for Prowlarr

This guide provides a step-by-step walkthrough for routing your **Prowlarr** indexer traffic through a **NordVPN SOCKS5 proxy**. This setup enhances privacy and can help bypass ISP-level blocking.

---

## 📋 Prerequisites

* An active **NordVPN** subscription.
* **Prowlarr** installed and running.

---

## 🏗️ Setup Instructions

### 1. Identify Proxy Server Details 📍
First, you need to select a proxy server location. You can find the specific server addresses in the official NordVPN documentation.

* **Reference Link:** https://support.nordvpn.com/hc/en-us/articles/20195967385745-NordVPN-proxy-setup-for-qBittorrent
* **Action:** Navigate to the **qBittorrent section** of that page and copy the **Host Address** (e.g., `amsterdam.nl.socks.nordhold.net`) and the **Port** (typically `1080`).

### 2. Retrieve Manual Service Credentials 🔑
Your standard NordVPN email and password will not work for SOCKS5 authentication. You must use your unique **Service Credentials** found in your dashboard.

* **Dashboard Link:** https://my.nordaccount.com/dashboard/nordvpn/
* **Action:** Log in, scroll down to the **Manual Setup** section, and copy your:
    * **Service Username**
    * **Service Password**

> [!IMPORTANT]
> **Treat these credentials like a private key.** Do not share them or include them in public code commits or screenshots.

### 3. Configure Proxy in Prowlarr ⚙️
Now, apply these details to Prowlarr to establish the connection.

1.  Open the Prowlarr Web UI.
2.  Navigate to **Settings** ➡️ **Indexers**.
    * *Note: Be sure you are in the **Settings** menu, not the main Indexer dashboard list.*
3.  Click the **[+]** icon under the **Proxies** section and select **SOCKS5**.
4.  Fill in the following fields:
    * **Name:** `NordVPN Proxy`
    * **Host:** *(The address from Step 1)*
    * **Port:** `1080`
    * **Username & Password:** *(The Service Credentials from Step 2)*

### 4. Implement Tagging for Traffic Routing 🏷️
To ensure specific indexers use the proxy, you must link them using **Tags**. This ensures that only the traffic you want is routed through the proxy.

* **In Proxy Settings:** Add a specific tag (e.g., `proxy-tag`) to the proxy configuration you just created.
* **In Indexer Settings:** Go to your individual Torrent or Usenet indexers and add the **exact same tag** (`proxy-tag`) to their configuration. This "links" the indexer to the proxy.

---

## ✅ Verification
Once configured, use the **Test** button within the Prowlarr Proxy settings. A green checkmark confirms that Prowlarr is successfully communicating with the NordVPN server.