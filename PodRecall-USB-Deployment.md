# USB Deployment Guide

**Last Updated:** 2026-01-18

This guide explains how to build the Podrecaller app locally and deploy it to a physical device connected via USB.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Android Deployment](#android-deployment)
- [iOS Deployment](#ios-deployment)
- [WSL2 Development](#wsl2-development)
- [Troubleshooting](#troubleshooting)
- [Development Tips](#development-tips)

---

## Prerequisites

### General Requirements

1. **Node.js 18+** installed
   ```bash
   node --version  # Should be 18.x or higher
   ```

2. **Project Dependencies** installed
   ```bash
   cd /home/james/GolandProjects/podrecaller
   npm install
   ```

3. **USB Cable** - Use a quality USB cable that supports data transfer (not charging-only cables)

### Platform-Specific Requirements

#### For Android:
- **Android Studio** with Android SDK installed
- **Android SDK configured** (see Android SDK Setup below)
- **USB Debugging** enabled on your Android device
- **Device drivers** installed (if on Windows)

#### For iOS:
- **macOS** (required for iOS development)
- **Xcode** (latest version recommended)
- **CocoaPods** installed
- **Apple Developer account** (free account works for local development)

---

## Android SDK Setup

Before you can build for Android, you need to configure the Android SDK location. The build system needs to know where your Android SDK is installed.

### Option 1: Create local.properties (Recommended)

Create a file at `android/local.properties` with your SDK location:

```bash
# Navigate to the android directory
cd android

# Create local.properties file
echo "sdk.dir=/path/to/your/android-sdk" > local.properties
```

**Common SDK locations:**
- **Linux:** `/usr/lib/android-sdk` or `~/Android/Sdk`
- **macOS:** `~/Library/Android/sdk`
- **Windows:** `C:\Users\YourUsername\AppData\Local\Android\Sdk`

**To find your SDK location:**
- Open Android Studio → Settings → Appearance & Behavior → System Settings → Android SDK
- The path is shown at the top as "Android SDK Location"

**Example local.properties:**
```
sdk.dir=/usr/lib/android-sdk
```

**Note:** The `local.properties` file is machine-specific and is already in `.gitignore`. Do not commit it to version control.

### Option 2: Set ANDROID_HOME Environment Variable

Alternatively, you can set the `ANDROID_HOME` environment variable:

**Linux/macOS:**
```bash
# Add to ~/.bashrc or ~/.zshrc
export ANDROID_HOME=/usr/lib/android-sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools

# Reload your shell configuration
source ~/.bashrc  # or source ~/.zshrc
```

**Windows:**
1. Open System Properties → Advanced → Environment Variables
2. Add new System Variable:
   - Name: `ANDROID_HOME`
   - Value: `C:\Users\YourUsername\AppData\Local\Android\Sdk`
3. Add to Path: `%ANDROID_HOME%\platform-tools`

### Verify SDK Installation

After configuring, verify your SDK is properly set up:

```bash
# Check if adb is accessible
adb --version

# List installed SDK components
sdkmanager --list_installed
```

If you get "command not found", your SDK path is not configured correctly.

### Install Required SDK Components

Ensure you have the required SDK components installed via Android Studio:

1. Open Android Studio
2. Go to Settings → Appearance & Behavior → System Settings → Android SDK
3. Under SDK Platforms tab, install:
   - Android 14.0 (API 36) - as specified in build.gradle
   - Android 13.0 (API 33) - recommended for compatibility
4. Under SDK Tools tab, install:
   - Android SDK Build-Tools 36.0.0
   - Android SDK Platform-Tools
   - Android Emulator (optional)
   - NDK 27.1.12297006

---

## Android Deployment

### Step 1: Enable USB Debugging on Your Android Device

1. Open **Settings** on your Android device
2. Navigate to **About Phone**
3. Tap **Build Number** 7 times to enable Developer Options
4. Go back to **Settings** → **Developer Options**
5. Enable **USB Debugging**
6. Enable **Install via USB** (if available)

### Step 2: Connect Your Device

1. Connect your Android device to your computer via USB
2. On your device, you'll see a prompt to "Allow USB debugging" - tap **Allow**
3. Verify the connection:
   ```bash
   adb devices
   ```
   You should see your device listed. If not, see [Troubleshooting](#android-device-not-detected)

### Step 3: Build and Deploy (Expo Method - Recommended)

This is the simplest method and recommended for this project:

```bash
# Make sure you're in the project root
cd /home/james/GolandProjects/podrecaller

# Build and deploy to connected Android device
npm run expo:android
```

**What happens:**
- Expo will detect your connected device
- Build the native Android app
- Install it on your device
- Start the Metro bundler
- Launch the app

### Step 4: Build and Deploy (React Native CLI Method - Alternative)

If you prefer the traditional React Native CLI approach:

```bash
# Terminal 1: Start Metro bundler
npm start

# Terminal 2: Build and deploy
npm run android
```

### Development Mode

Once installed, the app will be in development mode:
- Metro bundler serves JavaScript code
- Changes you make are reflected via hot reload
- Shake your device to open the developer menu
- Press `R` twice to reload the app

---

## iOS Deployment

### Step 1: Install iOS Dependencies

First-time setup only:

```bash
cd /home/james/GolandProjects/podrecaller

# Install Ruby dependencies (for CocoaPods)
bundle install

# Install CocoaPods dependencies
cd ios
bundle exec pod install
cd ..
```

### Step 2: Configure Code Signing

1. Open the project in Xcode:
   ```bash
   open ios/podrecaller.xcworkspace
   ```

2. In Xcode:
   - Select the project in the left sidebar
   - Select the **Signing & Capabilities** tab
   - Choose your **Team** (your Apple ID)
   - Xcode will automatically manage signing for you

### Step 3: Connect Your iOS Device

1. Connect your iPhone/iPad via USB
2. Unlock your device
3. If prompted "Trust This Computer?" on your device, tap **Trust**
4. Enter your device passcode if requested

### Step 4: Build and Deploy (Expo Method - Recommended)

```bash
# Make sure you're in the project root
cd /home/james/GolandProjects/podrecaller

# Build and deploy to connected iOS device
npm run expo:ios
```

If you have multiple devices/simulators, Expo will ask you to choose which one to use.

### Step 5: Build and Deploy (React Native CLI Method - Alternative)

```bash
# Terminal 1: Start Metro bundler
npm start

# Terminal 2: Build and deploy
npm run ios
```

To specify a particular device:
```bash
npm run ios -- --device "Your iPhone Name"
```

### Step 6: Trust the Developer Certificate (First Time Only)

After the app installs, you may need to trust the developer certificate:

1. On your device, go to **Settings** → **General** → **VPN & Device Management**
2. Find your Apple ID under "Developer App"
3. Tap it and select **Trust**
4. Confirm by tapping **Trust** again
5. Now you can open the app

---

## WSL2 Development

Windows Subsystem for Linux 2 (WSL2) requires special handling for Android development because:

- **Virtual Network**: WSL2 runs in a separate virtual network from Windows
- **USB Passthrough**: USB devices must be explicitly attached to WSL2 via usbipd
- **Network Isolation**: Your phone typically cannot reach WSL2's internal IP directly

### Quick Start (WSL2)

```bash
# Check your WSL2 environment
make wsl2-check

# Show complete setup guide
make wsl2-setup

# Run app with tunnel mode (recommended)
make wsl2-android-tunnel

# Or use auto-detection (uses tunnel on WSL2)
make deploy-phone
```

### Step 1: Install usbipd-win (Windows Side)

usbipd-win allows USB devices connected to Windows to be shared with WSL2.

**In Windows PowerShell (as Administrator):**

```powershell
# Install via winget
winget install usbipd
```

Or download the installer from: https://github.com/dorssel/usbipd-win/releases

### Step 2: Install usbip Client Tools (WSL2 Side)

**In your WSL2 terminal:**

```bash
# Update package list
sudo apt update

# Install required packages
sudo apt install linux-tools-generic hwdata

# Set up the usbip command
sudo update-alternatives --install /usr/local/bin/usbip usbip \
  /usr/lib/linux-tools/*-generic/usbip 20
```

### Step 3: Attach Your Android Device to WSL2

Each time you connect your Android device, you need to attach it to WSL2.

**In Windows PowerShell (as Administrator):**

```powershell
# List all USB devices
usbipd list

# You'll see output like:
# BUSID  VID:PID    DEVICE                   STATE
# 1-4    18d1:4ee7  Pixel 6                  Not shared

# Bind the device (one-time setup)
usbipd bind --busid 1-4

# Attach to WSL2 (repeat each time you reconnect)
usbipd attach --wsl --busid 1-4
```

**Verify in WSL2:**

```bash
# Check if device is detected
adb devices

# Should show your device:
# List of devices attached
# XXXXXXXX    device
```

### Step 4: Run the App

**Recommended: Tunnel Mode**

Tunnel mode uses Expo's ngrok integration to create a public URL that your phone can access regardless of network configuration:

```bash
make wsl2-android-tunnel
```

**Alternative: LAN Mode**

If your phone can reach WSL2's IP address (requires network configuration):

```bash
make wsl2-android-lan
```

**Auto-Detection**

The `deploy-phone` target automatically detects WSL2 and uses tunnel mode:

```bash
make deploy-phone
```

### Understanding WSL2 Network Modes

| Mode | How it works | Best for |
|------|--------------|----------|
| **Tunnel** | Creates ngrok tunnel, phone connects via internet | Most reliable, works everywhere |
| **LAN** | Uses WSL2's internal IP | Advanced users with network config |

### WSL2-Specific Troubleshooting

#### Device not detected after attach

1. **Verify attachment in Windows:**
   ```powershell
   usbipd list
   # Device should show "Attached - WSL"
   ```

2. **Restart adb server:**
   ```bash
   adb kill-server
   adb start-server
   adb devices
   ```

3. **Check USB debugging authorization:**
   - Look for a popup on your phone asking to authorize the connection
   - Tap "Allow" and check "Always allow from this computer"

4. **Verify usbip in WSL2:**
   ```bash
   lsusb
   # Should show your Android device
   ```

#### Tunnel connection issues

1. **Install ngrok for Expo:**
   ```bash
   npm install @expo/ngrok
   ```

2. **Check tunnel logs:**
   ```bash
   cat /tmp/expo-tunnel.log
   ```

3. **Try restarting Expo:**
   ```bash
   make expo-kill
   make wsl2-android-tunnel
   ```

#### LAN mode connection failures

LAN mode in WSL2 is challenging because WSL2's virtual network is not directly accessible from devices on your WiFi network. If LAN mode isn't working:

1. Use tunnel mode instead (recommended)
2. Or set up port forwarding from Windows to WSL2:
   ```powershell
   # In Windows PowerShell (as Administrator)
   netsh interface portproxy add v4tov4 listenport=8081 listenaddress=0.0.0.0 connectport=8081 connectaddress=$(wsl hostname -I | ForEach-Object { $_.Trim().Split()[0] })
   ```

#### WSL2 IP keeps changing

WSL2's IP address changes on each restart. The Makefile automatically detects the current IP, but if you need it manually:

```bash
# Get WSL2 IP
hostname -I | awk '{print $1}'
```

### WSL2 Make Targets Reference

| Target | Description |
|--------|-------------|
| `make wsl2-check` | Check WSL2 environment, SDK, and device status |
| `make wsl2-setup` | Display complete WSL2 setup guide |
| `make wsl2-android-tunnel` | Run app with Expo tunnel mode (recommended) |
| `make wsl2-android-lan` | Run app with LAN mode using WSL2 IP |
| `make deploy-phone` | Auto-detect platform (uses tunnel on WSL2) |

---

## Troubleshooting

### Wrong Working Directory - "Could not read package.json"

**Problem:** Running npm commands fails with "ENOENT: no such file or directory, open '/some/path/package.json'"

**Error Message:**
```
npm error code ENOENT
npm error syscall open
npm error path /usr/lib/android-sdk/package.json
npm error errno -2
npm error enoent Could not read package.json: Error: ENOENT: no such file or directory
```

**Cause:** You're running npm commands from the wrong directory. NPM commands must be run from the Podrecaller project root directory where `package.json` is located.

**Solution:**

1. **Navigate to the project root directory:**
   ```bash
   cd /home/james/GolandProjects/podrecaller
   ```
   Or wherever you cloned the Podrecaller repository.

2. **Verify you're in the correct directory:**
   ```bash
   # Check that package.json exists
   ls -la package.json
   
   # Should show something like:
   # -rw-r--r-- 1 user user 2345 Oct 21 12:34 package.json
   ```

3. **Now run the npm command:**
   ```bash
   npm run expo:android
   # or
   npm run expo:ios
   ```

**Important:** All npm/node commands (`npm install`, `npm start`, `npm run expo:android`, etc.) must be executed from the project root directory (`/home/james/GolandProjects/podrecaller`), not from subdirectories like `android/`, `ios/`, or system directories like `/usr/lib/android-sdk`.

### Android SDK Location Not Found

**Problem:** Build fails with "SDK location not found" error

**Error Message:**
```
SDK location not found. Define a valid SDK location with an ANDROID_HOME 
environment variable or by setting the sdk.dir path in your project's 
local properties file at '/path/to/project/android/local.properties'.
```

**Solutions:**

1. **Create local.properties file (Recommended):**
   ```bash
   cd android
   echo "sdk.dir=/path/to/your/android-sdk" > local.properties
   ```
   Replace `/path/to/your/android-sdk` with your actual SDK path (see [Android SDK Setup](#android-sdk-setup) for common locations)

2. **Set ANDROID_HOME environment variable:**
   ```bash
   # Linux/macOS
   export ANDROID_HOME=/usr/lib/android-sdk
   
   # Add to ~/.bashrc or ~/.zshrc to make it permanent
   echo 'export ANDROID_HOME=/usr/lib/android-sdk' >> ~/.bashrc
   source ~/.bashrc
   ```

3. **Find your SDK location:**
   - Open Android Studio
   - Go to Settings → Appearance & Behavior → System Settings → Android SDK
   - Copy the "Android SDK Location" path shown at the top
   - Use this path in your local.properties or ANDROID_HOME

4. **Verify SDK is installed:**
   ```bash
   # Check if SDK exists
   ls -la /usr/lib/android-sdk  # or your SDK path
   
   # Check if adb works
   adb --version
   ```

5. **Install Android SDK if missing:**
   - Download and install [Android Studio](https://developer.android.com/studio)
   - During installation, it will set up the Android SDK
   - Or use [Android SDK Command-line Tools](https://developer.android.com/studio#command-tools)

### Android NDK License Not Accepted

**Problem:** Build fails with "Failed to install the following Android SDK packages as some licences have not been accepted" for NDK (Native Development Kit)

**Error Message:**
```
com.android.builder.sdk.LicenceNotAcceptedException: Failed to install the following Android SDK packages as some licences have not been accepted.
     ndk;27.0.12077973 NDK (Side by side) 27.0.12077973
To build this project, accept the SDK license agreements and install the missing components using the Android Studio SDK Manager.
```

**Cause:** React Native with the New Architecture enabled requires the Android NDK. The NDK license must be accepted before the build system can use or install it.

**Solutions:**

**Option 1: Accept NDK License via Script (Recommended)**

Run the provided script with sudo to accept the NDK license:

```bash
# From project root
sudo bash scripts/accept-ndk-license.sh
```

The script will create the required `android-sdk-preview-license` file in your Android SDK's licenses directory.

**Option 2: Accept All Licenses via Makefile**

```bash
make accept-android-licenses
```

This runs `sdkmanager --licenses` to accept all Android SDK licenses, but may not always create the NDK preview license file.

**Option 3: Manual License Acceptance**

1. **Via Android Studio (Easiest):**
   - Open Android Studio
   - Go to Settings/Preferences → Appearance & Behavior → System Settings → Android SDK
   - Click "SDK Tools" tab
   - Check "NDK (Side by side)"
   - Click "Apply" - this will prompt you to accept the license
   - Click "OK" to accept the license and install NDK

2. **Via sdkmanager command line:**
   ```bash
   # Find sdkmanager location
   # Usually: /usr/lib/android-sdk/cmdline-tools/latest/bin/sdkmanager
   
   # Accept all licenses
   sdkmanager --licenses
   
   # Or install NDK specifically (will prompt for license)
   sdkmanager "ndk;27.0.12077973"
   ```

3. **Manual license file creation:**
   ```bash
   # Create the license file manually
   sudo bash -c 'echo "84831b9409646a918e30573bab4c9c91346d8abd" > /usr/lib/android-sdk/licenses/android-sdk-preview-license'
   
   # Verify the file was created
   ls -la /usr/lib/android-sdk/licenses/
   ```

**Verify the Fix:**

After accepting the license, test the build:

```bash
make build-android
```

If successful, you should see:
```
✓ Android APK built successfully!
Location: android/app/build/outputs/apk/debug/app-debug.apk
```

**Note:** The project is configured to work without NDK by setting `ext.ndkVersion = null` in `android/build.gradle`, but React Native's Gradle plugin still checks for the license when the New Architecture is enabled. Accepting the license resolves this without requiring NDK installation.

### Android Device Not Detected

**Problem:** `adb devices` shows no devices or "unauthorized"

**Solutions:**

1. **Check USB cable:** Use a different cable that supports data transfer
2. **Revoke and re-authorize:**
   - On device: Settings → Developer Options → Revoke USB debugging authorizations
   - Disconnect and reconnect USB
   - Tap "Allow" when prompted
3. **Restart ADB:**
   ```bash
   adb kill-server
   adb start-server
   adb devices
   ```
4. **Check USB mode:** On your device, when connected, swipe down and tap the USB notification. Select "File Transfer" or "PTP" mode (not "Charging only")
5. **Install device drivers (Windows):** Download and install drivers from your device manufacturer's website

### Metro Bundler Connection Issues

**Problem:** App installs but shows "Unable to connect to Metro"

**Solutions:**

1. **Check that Metro is running:**
   ```bash
   npm start
   ```
2. **Clear Metro cache:**
   ```bash
   npm start -- --reset-cache
   ```
3. **Check device and computer are on same network** (if using wireless debugging)
4. **Ensure port 8081 is not blocked** by firewall

### Build Failures

**Problem:** Build fails with errors

**Solutions:**

1. **Clean and rebuild:**
   ```bash
   # Android
   cd android
   ./gradlew clean
   cd ..
   npm run expo:android
   
   # iOS
   cd ios
   rm -rf Pods
   bundle exec pod install
   cd ..
   npm run expo:ios
   ```

2. **Clear all caches:**
   ```bash
   # Clear npm cache
   npm cache clean --force
   
   # Clear Metro cache
   rm -rf node_modules/.cache
   
   # Clear watchman (if installed)
   watchman watch-del-all
   
   # Reinstall dependencies
   rm -rf node_modules
   npm install
   ```

3. **For Android Gradle errors:**
   ```bash
   cd android
   ./gradlew clean
   ./gradlew --stop
   cd ..
   ```

### iOS Code Signing Issues

**Problem:** Code signing errors in Xcode

**Solutions:**

1. **Use automatic signing:** In Xcode, enable "Automatically manage signing"
2. **Check Team:** Ensure your Apple ID is added in Xcode → Preferences → Accounts
3. **Change Bundle ID:** If conflicts occur, change the bundle identifier in Xcode
4. **Clean build folder:** In Xcode, Product → Clean Build Folder (Shift+Cmd+K)

### Device Permission Issues (iOS)

**Problem:** "Developer Mode Required" on iOS 16+

**Solution:**
1. On device: Settings → Privacy & Security → Developer Mode
2. Enable Developer Mode
3. Restart your device
4. Confirm when prompted after restart

### App Crashes on Launch

**Problem:** App installs but crashes immediately

**Solutions:**

1. **Check device logs:**
   ```bash
   # Android
   adb logcat | grep -i "ReactNative"
   
   # iOS
   # Use Console app on macOS to view device logs
   ```

2. **Rebuild in release mode to test:**
   ```bash
   # Android
   npm run expo:android -- --variant release
   
   # iOS - build release in Xcode
   ```

3. **Check native dependencies:**
   - Ensure all native modules are properly linked
   - Run pod install again for iOS
   - Clean and rebuild

---

## Development Tips

### Fast Refresh and Hot Reload

- **Fast Refresh** is enabled by default in development mode
- Edit your JavaScript/TypeScript files and see changes instantly
- If Fast Refresh fails, shake device and tap "Reload"

### Debug Menu

**Android:**
- Shake the device or press Ctrl+M (emulator) / Cmd+M (Mac emulator)
- Or run: `adb shell input keyevent 82`

**iOS:**
- Shake the device or press Cmd+D (simulator)

### Remote Debugging

1. Open Debug Menu
2. Select "Debug" or "Open Debugger"
3. Chrome DevTools will open for debugging

### Production Builds

For testing production builds locally:

**Android:**
```bash
# Build APK
cd android
./gradlew assembleRelease
# APK location: android/app/build/outputs/apk/release/app-release.apk

# Install manually
adb install android/app/build/outputs/apk/release/app-release.apk
```

**iOS:**
```bash
# Build in Xcode with Release scheme
# Product → Scheme → Edit Scheme → Run → Build Configuration → Release
```

### Viewing Logs

**Android:**
```bash
# View all logs
adb logcat

# Filter for React Native logs
adb logcat | grep -E "ReactNative|ReactNativeJS"

# Filter for specific tag
adb logcat -s "Podrecaller"
```

**iOS:**
```bash
# Use Console app on macOS
# Or in Terminal:
xcrun simctl spawn booted log stream --predicate 'processImagePath endswith "Podrecaller"'
```

### Checking App Performance

**Android:**
```bash
# Monitor FPS and memory
adb shell dumpsys gfxinfo <package-name>
```

**iOS:**
- Use Xcode's Instruments tool
- Profile → Time Profiler or Allocations

---

## Quick Reference

### Most Common Commands

```bash
# Install dependencies (first time or after pulling changes)
npm install

# Start Expo dev server (choose platform in UI)
npm run expo:start

# Build and run on connected Android device
npm run expo:android

# Build and run on connected iOS device (macOS only)
npm run expo:ios

# Check connected Android devices
adb devices

# Restart Metro bundler with clean cache
npm start -- --reset-cache

# Run tests
npm test
```

### Device Setup Checklist

**Android:**
- [ ] USB Debugging enabled
- [ ] Device authorized (check with `adb devices`)
- [ ] USB cable supports data transfer
- [ ] "Install via USB" enabled (if available)

**iOS:**
- [ ] Device connected and unlocked
- [ ] Device trusted ("Trust This Computer")
- [ ] Developer Mode enabled (iOS 16+)
- [ ] Code signing configured in Xcode
- [ ] Developer certificate trusted on device

---

## Getting Help

If you encounter issues not covered in this guide:

1. **Check React Native documentation:** https://reactnative.dev/docs/running-on-device
2. **Check Expo documentation:** https://docs.expo.dev/workflow/run-on-device/
3. **Check project README:** `/home/james/GolandProjects/podrecaller/README.md`
4. **Review project guidelines:** `/home/james/GolandProjects/podrecaller/docs/guidelines.md`
5. **Check GitHub issues:** Search for similar problems in the repository

---

## Summary

**Quick Start for Android:**
```bash
# 1. Enable USB debugging on device
# 2. Connect device via USB
# 3. Run:
npm run expo:android
```

**Quick Start for iOS:**
```bash
# 1. Connect device via USB
# 2. Trust computer on device
# 3. Run:
npm run expo:ios
```

That's it! The app will build, install, and launch on your device with live reload enabled for development.

---

**Document Version:** 1.0  
**Last Updated:** 2026-01-18  
**Project:** Podrecaller Mobile App
