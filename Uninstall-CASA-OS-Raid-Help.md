## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 💾 Restoring RAID Access After Uninstalling CasaOS

So, you uninstalled CasaOS? **Don't panic!** 😅

Your data is safe. CasaOS was just a "dashboard" or remote control for your drives. The actual storage engine (Linux software RAID) is still running under the hood. You just need to tell your operating system where to find it.

Follow these steps to get your files back.

You can also watch my video on uninstalling CasaOS safely here... https://youtu.be/1UQO0fDhegY?si=lIPSysuPhUzooINN

---

## 🛠️ Prerequisites
You need to open your **Terminal** (command line).
* If you are on the computer directly, open the Terminal app.
* If you are on another computer, SSH into your server.

---

## 🔍 Step 1: Find Your RAID Name
We need to know what the system calls your RAID array. It is usually something like `md0` or `md127`.

1. Run this command to list your storage devices:
   ```bash
   lsblk -o NAME,SIZE,TYPE,FSTYPE
   ```

2. **Look at the output.** Find the row where the `TYPE` says **raid** or the `FSTYPE` says `linux_raid_member`. The parent name is what you want.

   **Example Output:**
   ```text
   NAME    SIZE  TYPE  FSTYPE
   sda     4T    disk  linux_raid_member
   └─md0   4T    raid1 ext4    <-- THIS is what you are looking for (md0)
   ```

---

## 📂 Step 2: Create a "Door" (Mount Point)
In Linux, drives don't just appear as "D:". You have to create a folder to act as a "door" to view the files.

1. Create a new folder (we will call it `my_raid`):
   ```bash
   sudo mkdir -p /mnt/my_raid
   ```
   *(Type your password if asked. It won't show on screen while typing, that is normal! Just hit Enter.)*

---

## 🔌 Step 3: Connect the Drive
Now, let's connect your RAID device (`md0`) to that new folder.

1. Mount the drive (Replace `md0` with the name you found in Step 1):
   ```bash
   sudo mount /dev/md0 /mnt/my_raid
   ```

2. **Verify your files are there:**
   ```bash
   ls /mnt/my_raid
   ```
   🎉 If you see your files, you are back in business!

---

## 🔄 Step 4: Make it Permanent (Auto-Mount)
If you restart your computer now, you will lose the connection. Let's make it connect automatically on boot.

> **⚠️ Warning:** Be careful typing here. We will use a "safety flag" so your computer doesn't get stuck if the drive is missing.

1. **Get the UUID (Unique ID):**
   Names like `md0` can change. UUIDs never change.
   ```bash
   sudo blkid /dev/md0
   ```
   Copy the text inside the quotes after `UUID=`.
   *(Example: `a1b2c3d4-e5f6-4g7h...`)*

2. **Edit the system file:**
   ```bash
   sudo nano /etc/fstab
   ```

3. **Add the configuration:**
   Use your arrow keys to go to the very bottom of the file. Paste this line (replace the UUID with yours):

   ```text
   UUID=paste-your-uuid-here  /mnt/my_raid  ext4  defaults,nofail  0  0
   ```

   > **Note:** The `nofail` part is crucial. It ensures your computer still boots up even if the hard drives have an error.

4. **Save and Exit:**
   * Press `Ctrl + O` then `Enter` (Save).
   * Press `Ctrl + X` (Exit).

---

### ✅ Done!
Your RAID is now a permanent part of your system, independent of CasaOS.