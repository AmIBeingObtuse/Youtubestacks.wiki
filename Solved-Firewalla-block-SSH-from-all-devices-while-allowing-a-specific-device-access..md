## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 🛡️ Firewalla Guide: Restricting SSH Access

This guide explains how to configure your [Firewalla](https://firewalla.com/?rfsn=7967250.640af7) to ensure only **one specific device** (e.g., your tablet) can SSH into your home server, while blocking all other local traffic. 

This solution comes courtesy of the Firewalla support team (`help@firewalla.com`).

---

### 💡 The Logic
While you could use **UFW** on the server itself (`sudo ufw allow ssh/tcp from 10.200.26.12 to any port 22`), doing this at the Firewalla level centralizes your security and prevents the traffic from even reaching the server's local interface.

---

## 🛠️ Step 1: Block All Local SSH Traffic
This rule creates a "default deny" for SSH on the server.

* **Action:** `Block`
* **Matching:** Local Port `TCP 22`
* **Traffic From:** `All Local Networks`
* **On Device:** Select your **Home Server**
* **Active Time:** `Always`

## 🛠️ Step 2: Allow the Authorized Device
This rule creates the specific exception for your tablet. **Note:** This is applied to the *source* device.

* **Action:** `Allow`
* **Matching:** IP Address & Port (e.g., `192.168.1.59:22`)
* **On Device:** Select your **Android Tablet**
* **Direction:** `Outbound Only`
* **Active Time:** `Always`

---

## 🔑 Why This Works
The reason my initial attempt failed was because I tried to put the "Allow" rule on the server. By applying the **Allow** rule as an **Outbound** rule on the **Tablet**, Firewalla identifies the specific source traffic before it hits the global block rule on the server.

> [!IMPORTANT]
> Ensure you use the server's static IP and port 22 in the "Matching" field of Rule 2.

---

### 🤝 Credits
Special thanks to the Firewalla support team for resolving this via support access. 
**Reference:** `u/firewalla 86036`