## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 🚀 FlareSolverr Integration Guide

This guide explains how to deploy **FlareSolverr** using Docker and integrate it with **Prowlarr** to bypass Cloudflare security challenges and captchas.

Images below.

---


## 🐳 Step 1: Install FlareSolverr via Docker

FlareSolverr acts as a proxy server to navigate Cloudflare "Waiting Room" screens. It is best run as a background container.

### Option A: Docker Compose (Recommended) 🛠️
Add the following to your `docker-compose.yml` file:

```yaml
services:
  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      - LOG_LEVEL=info
      - TZ=UTC # Change to your local timezone
    ports:
      - 8191:8191
    restart: unless-stopped

```

### Option B: Docker CLI 💻

Run this command in your terminal to pull and start the container:

```bash
docker run -d \
  --name=flaresolverr \
  -p 8191:8191 \
  -e LOG_LEVEL=info \
  --restart unless-stopped \
  ghcr.io/flaresolverr/flaresolverr:latest

```

---

## 🛰️ Step 2: Configure FlareSolverr in Prowlarr

Once the container is running, you must link it to Prowlarr as an Indexer Proxy.

1. Open **Prowlarr** and go to **Settings** > **Indexers**. (Note this is different from the primary list of torrent/usenet indexers. Different screen altogether. 
2. Click the **+ (Plus)** button to add a new proxy.
3. Select **FlareSolverr** from the list.
4. Fill in the following details:
* **Name:** `FlareSolverr`
* **Host:** `http://flaresolverr:8191` (if using Docker DNS) or `http://[YOUR-SERVER-IP]:8191`
* **Tags:** Type **`flare`** and press **Enter**. 🏷️


5. Click **Test** (you should see a green checkmark) and then **Save**.

---

## 🏷️ Step 3: Link Indexers to FlareSolverr

FlareSolverr will only be used for indexers that you specifically tag. This prevents unnecessary overhead for sites that don't use Cloudflare.

1. In Prowlarr, go to the **Indexers** page.
2. Find an indexer that frequently triggers Cloudflare blocks (e.g., *1337x* or *TorrentGalaxy*).
3. Click the **Wrench Icon (Edit)**.
4. Scroll down to the **Tags** field.
5. Add the tag: **`flare`**.
> **Note:** This must match the tag you created in Step 2 exactly.


6. Click **Save**.

---

## 🔍 How to Verify It's Working

* **Logs:** Check the FlareSolverr Docker logs. You should see messages like `Browser checking...` followed by `Challenge solved!` when a search is performed.
* **Prowlarr:** Go to **History** in Prowlarr. If a search previously failed with a `403 Forbidden` or `Cloudflare` error and now succeeds, the setup is working perfectly. ✅

---

> [!TIP]
> If you are running multiple instances of FlareSolverr for different locations, you can use unique tags like `flare-uk` or `flare-us` to route specific indexers to specific proxies.

Images below:

<img width="720" height="191" alt="Screenshot 2025-12-24 050259" src="https://github.com/user-attachments/assets/e351d162-a926-478d-a503-be124ffa49f2" />
<img width="691" height="213" alt="Screenshot 2025-12-24 050045" src="https://github.com/user-attachments/assets/400b8cea-61bb-4819-86d3-ee525a08c041" />
<img width="717" height="177" alt="Screenshot 2025-12-24 045812" src="https://github.com/user-attachments/assets/d53bb45b-2558-45b9-9027-0ec07f53f3f6" />
<img width="674" height="173" alt="Screenshot 2025-12-24 050305" src="https://github.com/user-attachments/assets/60034874-8ede-4907-9cbb-6eb1e3ef927e" />
<img width="713" height="851" alt="Screenshot 2025-12-24 050542" src="https://github.com/user-attachments/assets/0e387ea7-660d-4f45-94e6-d89e27112130" />
<img width="714" height="371" alt="Screenshot 2025-12-24 050524" src="https://github.com/user-attachments/assets/48b19f21-ed7a-4d8e-a97e-bbc834f58015" />
<img width="563" height="266" alt="Screenshot 2025-12-24 050518" src="https://github.com/user-attachments/assets/4a3a7242-5ab9-4629-8bfd-8c82ae40b43a" />
