## Support the Channel ☕
If you found this guide helpful and are feeling extra appreciative, consider supporting the channel:
 * **Donate me a KO-FI:** https://www.ko-fi.com/kltechvideos
 * **Follow on X (Twitter):** https://x.com/kltechvideos (Help me beat the algorithm! 😂)
 * **Subscribe on YT (YouTube):** https://www.youtube.com/@kltechvideos
 * **Checkout the Blog for more cool projects!:** https://blog.kltechvideos.co.uk
 * **Don't forget to let me know what content you are watching or reading on my socials!**


# 🔐 How to Reset a Nextcloud AIO Admin Password

This guide explains how to reset the admin password for a **Nextcloud All-In-One (AIO)** instance using the command line.

---

### 📋 Prerequisites

* **Access:** Terminal access to the host machine.
* **Service:** Docker must be installed and running.
* **Permissions:** You need `sudo` or root privileges.

---

### 🚀 Step-by-Step Instructions

#### 1. Access the Nextcloud Container

The Nextcloud AIO instance runs several containers. You must execute the reset command inside the `nextcloud-aio-nextcloud` container.

**Run the following command:**

```bash
sudo docker exec -it nextcloud-aio-nextcloud bash

```

#### 2. Reset the Password

Inside the container shell, use the Nextcloud `occ` utility.

> [!IMPORTANT]
> 💡 If your username is not "admin", replace the word `admin` at the end of the command with your specific username.

**Run this command:**

```bash
sudo -u www-data php /var/www/nextcloud/occ user:resetpassword admin

```

#### 3. Follow the Prompts ⌨️

The terminal will ask you to:

1. **Enter** the new password.
2. **Confirm** the new password.

Type `exit` when finished to return to your main terminal. ✅

---

### ⚡ Quick Method (One-Liner)

Use this command to reset the password without entering the container shell manually:

```bash
sudo docker exec --user www-data -it nextcloud-aio-nextcloud php /var/www/nextcloud/occ user:resetpassword admin

```

---

### 🔗 References

* 🌐 [[Nextcloud Community: Reset or create new admin user from CLI](https://help.nextcloud.com/t/reset-or-create-new-admin-user-from-cli-in-docker-environment/170964/2)](https://help.nextcloud.com/t/reset-or-create-new-admin-user-from-cli-in-docker-environment/170964/2)

---
