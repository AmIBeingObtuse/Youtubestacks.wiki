## ZimaOS Home Media Server: The Complete Setup Guide 📺

https://youtu.be/Pr7tPDe3Fks?si=7FVfVcsrYa5rFLkG

Welcome! This documentation will walk you through building a high-performance home media server on ZimaOS to manage and stream public domain and personal media using the 'Arrs' stack and Jellyfin.
> ⚠️ **Disclaimer:** This guide is for legal media management. KL Tech Videos does not endorse or encourage piracy of any kind. Footage used in demonstrations includes *Night of the Living Dead* (1968) and *The Dick Van Dyke Show* S02E20, both of which are in the Public Domain.
> 
## Support the Channel ☕
If you found this guide helpful and are having a good day, consider supporting the channel:
 * **Buy me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
## Required Downloads & Tools 🛠️
 * **ZIMA OS:** https://www.zimaspace.com/zimaos/download
 * **Balena Etcher:** https://etcher.balena.io/#download-etcher
**ZIMA Client Apps:**
 * 📱 **Android Play Store:** https://play.google.com/store/apps/details?id=net.icewhale.zima
 * 📱 **iOS App Store:** https://apps.apple.com/us/app/zima-client/id6743763150
**Essential Commands:**
 * 🛑 **DO NOT SKIP:** User Creation & Permissions Commands
## Docker Compose Files 🐳
Pick the version that best fits your specific needs.
> ⚠️ **IMPORTANT VPN NOTE:** If you experience VPN issues, ensure you are not using free accounts. Many VPN providers do not allow manual credentials or manual deployments on free tiers!
> 
 * **Deluge & Gluetun VPN:** View File
 * **Deluge, SABnzbd & Gluetun:** View File
 * **Gluetun, Deluge, SABnzbd & Prowlarr:** View File
 * **Deluge & SABnzbd (No Gluetun):** View File
**Additional VPN & Usenet Resources:**
 * **Gluetun Provider Selector:** https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers
 * **Nord Manual Service & Server Credentials:** https://my.nordaccount.com/dashboard/nordvpn/manual-configuration/server-recommendation/
 * **Usenet Setup Guide (Video):** https://youtu.be/4IGKF-K_Rgc
## Hardware & GPU Notes 🖥️
**Nvidia GPU Users:**
Check if your GPU is on the official ZIMAOS Drivers List (bottom of page). Several users report that you do not need to install the Nvidia toolkit if you are using the dedicated "Jellyfin (Nvidia)" app from the Zima store.
If you *do* need to install the Nvidia toolkit, do this *before* setting up the Jellyfin app:
 1. Open the developer console in ZimaOS settings.
 2. Enable SSH.
 3. Use the web terminal to install the toolkit: Nvidia Container Toolkit Install Guide
## Frequently Asked Questions (FAQ) ❓
### Permissions & File Visibility
**Q: My apps are not seeing my downloads or files?**
**A:** You likely skipped the part where we created our own user. Re-watch the video section starting at **10:41**.
**Q: I created the user, but I use an external drive, and it still doesn't work?**
**A:** You likely missed the chown command or haven't updated your volumes in each specific app. Go back to **15:25** in the video and ensure your paths match.
### Hardware Transcoding & Playback
**Q: I use Nvidia and still can't transcode.**
**A:** Ensure you have installed the Nvidia toolkit (link above) and that you are using the specific "Jellyfin for Nvidia" app from the ZimaOS store (see **01:11:50**). Also, check if your GPU is on the ZIMAOS drivers list. Remember: if your client supports "Direct Play," it won't transcode until it absolutely has to!
**Q: I use an Intel system (like Zimaboard) without a GPU, and transcoding isn't working.**
**A:** Try switching from Intel QSV to VAAPI in the Jellyfin settings. Again, remember that if your client supports "Direct Play," it won't transcode until it absolutely has to.
### VPN & Gluetun Configuration
**Q: Does Gluetun have a VPN kill switch?**
**A:** Yes. By default, Gluetun uses a strict internal firewall that blocks all traffic unless it passes through the VPN tunnel. If the VPN connection drops, the firewall prevents any data from leaking over your local internet.
 * **Added Security:** Go into your torrent client's settings (Deluge/qBittorrent) and set the Network Interface to tun0. This ensures that even if the firewall fails, the torrent client itself will refuse to broadcast data because it cannot find the specified VPN interface.
 * **More Info:** Gluetun Firewall Information
**Q: Does SABnzbd need to be behind Gluetun as well?**
**A:** There is an alternative compose file above that puts SABnzbd behind Gluetun, but it is generally unnecessary. Most Usenet servers use HTTPS TLS/SSL connections. Your ISP can see you navigate to [https://usenet.com](https://usenet.com), but nothing past the forward slash (e.g., [https://usenet.com/files](https://usenet.com/files)). Routing it through a VPN usually just results in speed loss rather than providing additional privacy.
**Q: Why don't you put the *Arr apps behind Gluetun, and does your ISP see what you're doing?**
**A:** You generally don't need the *Arr apps behind a VPN unless your ISP actively blocks the indexer websites. When *Arrs search for media, they use HTTPS. However, your torrent downloader (like Deluge) **MUST** go behind Gluetun. Torrenting is peer-to-peer, meaning your public IP address is visible to everyone in the swarm. Gluetun masks your real IP.
**Q: The compose file for Deluge/Gluetun is throwing compose errors (e.g., "bind mount doesn't exist").**
**A:** It is highly likely that when you put your paths into the compose file, you forgot to include /media at the beginning. ZimaOS puts any RAID arrays you create under /media. For example, /ssd-storage/docker/gluetunstack/gluetun needs to be entered as /media/ssd-storage/docker/gluetunstack/gluetun.
**Q: Gluetun does not launch and does not provide a VPN IP address.**
**A:** This is almost always a bad credentials setup. Make sure you are using the *manual* credentials provided by your VPN provider, not your standard login. For example, NordVPN requires you to find your manual credentials in your account dashboard. Additionally, not all providers allow WireGuard in Gluetun (like Privado) — you may need to use OpenVPN login credentials instead.
**Q: Gluetun still doesn't work for me, and I've tried everything above!**
**A:** IMPORTANT: Make sure you are not using free VPN accounts. Many providers do not allow manual credentials or manual deployments on free tiers!
## Video Chapters ⏱️
 * **0:00** Intro
 * **01:52** Download ZIMA OS
 * **02:08** Install Balena Etcher & flash ZIMA OS to USB
 * **02:37** Install ZIMA OS (Boot from USB)
 * **03:36** Setup ZIMA OS Client on Smartphone
 * **04:35** Launch ZIMA OS on desktop
 * **05:46** Setup Raid or Drive on ZIMA OS
 * **08:17** ZIMA OS Plus
 * **10:41** Create a dedicated user on ZIMA OS for permissions
 * **17:55** Install Deluge & Gluetun VPN on ZIMA OS
 * **31:20** Install Flaresolver on ZIMA OS
 * **32:36** Install and setup Prowlarr on ZIMA OS
 * **40:30** Install and setup Radarr on ZIMA OS
 * **47:04** Install and setup Sonarr on ZIMA OS
 * **53:00** Demonstration: Downloaders working with Arrs & Jellyfin
 * **01:00:21** Install and setup SABNZBD on ZIMA OS
 * **01:10:34** Install Jellyfin (Nvidia GPU version)
 * **01:16:21** Install and setup Jellyfin (Intel or AMD)
