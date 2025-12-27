# 📱 ADB Reverse Port Forwarding Helper

Use this guide to bridge your Android device's localhost to your development machine. This allows your app to access APIs running locally on your computer.

> **💡 How to use this guide:** Follow the steps below in order. Click the `▶` arrows to reveal details if you get stuck.

---

### 🟢 Phase 1: Preparation

- [ ] **Connect Device:** Ensure your Android device is plugged in via USB.
- [ ] **USB Debugging:** Verify that "USB Debugging" is enabled in Developer Options.

# Android Debug Bridge (ADB) Setup



To allow your physical Android device to communicate with the API running on your local machine (localhost), you must reverse the ports using adb. This bridges the device's localhost to your computer's localhost.



**1. Check Connected Devices** <br>

First, ensure your Android device is connected and recognized by ADB.



`C:\Program Files (x86)\Android\android-sdk\platform-tools> adb devices`<br>

`List of devices attached` <br>

`2o3fu89c069d4rce        device`



**2. Check Existing Reverse Connections** <br>

Check if any reverse port mappings are already active.



`C:\Program Files (x86)\Android\android-sdk\platform-tools> adb reverse --list` <br>

`(No output indicates no active reverse connections)`



**3. Map Ports** <br>

Run the following commands to map the HTTP (5000) and HTTPS (5001) ports from your Android device to your local machine.



Map HTTP (Port 5000): <br>



`C:\Program Files (x86)\Android\android-sdk\platform-tools> adb reverse tcp:5000 tcp:5000` <br>

`5000`



**Map HTTPS (Port 5001):**



`C:\Program Files (x86)\Android\android-sdk\platform-tools> adb reverse tcp:5001 tcp:5001` <br>

`5001`



**4. Verify Configuration** <br>

Run the list command again to confirm the ports are successfully reversed. <br>



`C:\Program Files (x86)\Android\android-sdk\platform-tools> adb reverse --list` <br>

`UsbFfs tcp:5000 tcp:5000` <br>

`UsbFfs tcp:5001 tcp:5001`



# Note: If you disconnect the USB cable or restart the device, you will need to run these commands again. 


---

### Option 2: Windows Automation Script (`.bat`)
If you prefer to automate this task so you don't have to type the commands every time, save the code below as **`adb_setup.bat`**.

```batch
@echo off
TITLE Android ADB Port Reverse Helper
CLS

ECHO ---------------------------------------------------
ECHO      ANDROID ADB REVERSE PORT SETUP
ECHO ---------------------------------------------------
ECHO.

:: 1. Check for devices
ECHO [1] Checking for connected devices...
adb devices
IF %ERRORLEVEL% NEQ 0 (
    ECHO ERROR: ADB not found or not working.
    PAUSE
    EXIT /B
)
ECHO.

:: 2. Set the reverse ports
ECHO [2] Mapping HTTP Port (5000)...
adb reverse tcp:5000 tcp:5000

ECHO [3] Mapping HTTPS Port (5001)...
adb reverse tcp:5001 tcp:5001
ECHO.

:: 3. Verify
ECHO [4] Verifying active rules...
ECHO ---------------------------------------------------
adb reverse --list
ECHO ---------------------------------------------------
ECHO.
ECHO SUCCESS: Ports 5000 and 5001 are now bridged to Android.
ECHO.
PAUSE