# Recommended Apps for GOS Phones & Self-Hosting Enthusiasts

I have seen and replied to so many posts here regarding recommended apps for GOS phones/users. I thought I would list all the ones I use in case you were looking for some solid options.

Most are open-source, and their code can be reviewed on GitHub. Most of these can be self-hosted (which is how I run them on my homelab server), but they also support online or offline syncing.

## 📝 Notes & Documentation

*   **[Joplin](https://github.com/laurent22/joplin-android/releases):** A notes and documentation app that supports multiple formats such as Markdown and rich text.

## 🖼️ Gallery

*   **[Aves](https://github.com/deckerst/aves):** I originally wanted a gallery app that let me take stills and captures of video on my phone, but this also works exceptionally well as a daily gallery app.

## 🔖 Bookmarks & Links

*   **[Linkwarden](https://github.com/linkwarden/linkwarden):** A bookmark app packed with features like search, offline image captures of the sites you bookmark, collections, collaboration/sharing, and tags.

## 📁 File Manager
*   **[SambaLite](https://github.com/egdels/SambaLite):** My go-to SMB client if your server is properly locked down. It's open-source, on F-Droid, has no telemetry or third-party connections, and stores your credentials in the Android Keystore. Most importantly, it has per-connection toggles for **Require encryption (SMB3)** and **Require signing**, so it works with Samba servers set to `smb encrypt = required` and SMB 3.1.1 only. On my server it connects using **SMB 3.1.1 with AES-128-GCM encryption** (verified with `smbstatus`). Many other Android SMB apps fail against that kind of server with a vague `STATUS_ACCESS_DENIED` error.
    *   *Note:* SambaLite doesn't support AES-256 encryption. If you force AES-256 only on your server (`server smb3 encryption algorithms`), it won't connect. Instead, list AES-256 first and keep AES-128-GCM as a fallback, so devices that support AES-256 still get it.
    *   If you find it useful, consider supporting the developer on **[Ko-fi](https://ko-fi.com/egdels)** ☕
*   **[Material Files](https://github.com/zhanghai/materialfiles):** A really great all-round file manager that can also access SMB (server storage over Samba) shares. *Note:* it can't connect to shares that require SMB encryption, so if your server enforces encryption, use SambaLite for those shares instead.

## 📦 App Managers & Installers

*   **[Obtainium](https://obtainium.imranr.dev/):** This is one of the best apps I have come across for people who want to distance themselves from the Play Store. It essentially lets you search for apps across GitHub, F-Droid, GitLab, Forgejo, RUstore, Huawei AppGallery, and more! It then pulls auto-updates according to your settings directly from those sources. It even lets you export apps to a folder on the device or import from a list.
*   **[F-Droid](https://f-droid.org/en/):** Probably needs no introduction. A fantastic app where you can add repositories to access a massive library of great open-source apps.

## 💻 SSH & Homelab Management

*   **[Termius](https://termius.com/index.html):** Not open-source, but in my opinion, it is by far the best Android SSH app out there. It has a slick interface, custom themes, and an AI feature where you type what you want to do on a connected server, and it spits out the command. The built-in snippets, SFTP server, and optional paid sync service are great.
    *   *Note:* I used `adb` commands to extract the app from my Z Fold7 to my Pixel 10 Pro Fold, but you can also easily grab it via APKPure.

---

## 🖥️ Exclusive Self-Hosted Apps 
*(Requires your own homelab server or VPS)*

*   **[Immich](https://github.com/immich-app/immich):** A high-performance, self-hosted Google Photos alternative where you host your own digital photo library. It features facial recognition, smart search, and a great Android app.
*   **[Vaultwarden](https://github.com/dani-garcia/vaultwarden):** An unofficial, lightweight Bitwarden-compatible server written in Rust. A password manager where you control your own data. It features an auto-password generator, a secrets vault, search, and is multi-user compatible.
*   **[Komga](https://github.com/gotson/komga):** A media server for comics, mangas, BDs, magazines, and eBooks. You can put as many books as you want onto your server and run your own Amazon Kindle-like service! I encourage you to only use books you own per the subreddit rules.