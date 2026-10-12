# 🛑 Block Forced System Updates on Samsung Galaxy Devices (Proceed at your own risk!)

This guide provides a foolproof method to delete a downloaded system update payload and permanently disable the background services that push forced update pop-ups on Samsung Galaxy devices. 📱💥

By disabling these specific packages, the "Software update" menu in the device settings is entirely neutralized, preventing any accidental or background installations. 🚫🔄

## ⚠️ Prerequisites (tested using a windows 11 machine, S23 ultra and oneui 8.0 with a pending 8.5 upgrade).

1. 💻 **A Windows PC**
2. 🛠️ **Android SDK Platform-Tools:** Download the official `.zip` from the Android Developer website and extract it to a folder on your computer.
3. 🔓 **USB Debugging Enabled:** On your phone, go to `Settings` > `Developer options` and toggle on `USB debugging`. *(If Developer Options is hidden, go to `About phone` > `Software information` and tap `Build number` 7 times).*

## 🔌 Step 1: Establish the ADB Connection

1. 📂 Open the folder where you extracted the `platform-tools`.
2. 🖱️ Click into the empty space in the Windows File Explorer address bar at the top of the window.
3. ⌨️ Type `powershell` and press **Enter**. This opens a terminal directly in the required directory.
4. 📱 Connect your phone to your PC via USB.
5. 💻 In the PowerShell window, run the following command:

   ```powershell
   .\adb devices

 * ✅ Authorize the connection: Check your phone screen. You will see a prompt asking to "Allow USB debugging?". Check the box for "Always allow from this computer" and tap Allow.
 * 🔄 Run .\adb devices again. You should now see the word device next to your phone's serial number, confirming a successful connection.
🗑️ Step 2: Wipe the Downloaded Update Payload
To reclaim your storage space and delete the update file currently sitting on your device, run the following commands. 🧹
Note: You must include the .\ prefix when running these commands in PowerShell.
.\adb shell pm clear com.sec.android.soagent
.\adb shell pm clear com.wssyncmldm

(Note: Depending on your region, some devices might use com.samsung.sdm. If a command returns an "Unknown package" error, it simply means that package isn't on your phone variant and can be safely ignored! 🤷‍♂️)
❄️ Step 3: Freeze the Update Services
Next, run these commands to freeze the system applications responsible for downloading firmware and pushing the persistent pop-up notifications. 🧊
.\adb shell pm disable-user --user 0 com.sec.android.soagent
.\adb shell pm disable-user --user 0 com.wssyncmldm

If successful, the terminal will return Package new state: disabled-user for each command. 🎉
🔍 Step 4: Verification
You can safely disconnect your phone. To verify the process worked:
 * ⚙️ Open your phone's Settings app.
 * 📜 Scroll to the bottom. The Software update menu option should now be completely inactive or entirely missing from the list. 👻
 * 💾 Your storage space previously taken up by the downloaded payload (usually 3GB - 5GB) will be reclaimed. 📈
⏪ How to Reverse the Process
If you ever wish to re-enable system updates in the future, reconnect your phone via ADB and run the exact same commands from Step 3, replacing disable-user with enable: 🔙
.\adb shell pm enable com.sec.android.soagent
.\adb shell pm enable com.wssyncmldm

This will restore the services and bring back the software update menu in your settings. 📲✨

