Installation Guide

This guide explains how to install RedTerm on an Android device.

Requirements

- Android 7.0 (API 24) or newer.
- An internet connection for downloading the application and Linux distributions.
- Sufficient free storage for the application and the distribution you want to install.

RedTerm does not require root access.

Option 1: Install from GitHub Releases

GitHub Releases is the primary download source.

1. Open the "RedTerm Releases" (https://github.com/GlobalTechInfo/RedTerm/releases/latest) page.
2. Download the APK attached to the latest release.
3. Open the downloaded APK on your Android device.
4. If Android asks, allow installation from that source.
5. Confirm the installation.
6. Open RedTerm.

If Android blocks installation, check the system's Install unknown apps setting for the browser or file manager you used.

Option 2: Install through the project's F-Droid repository

RedTerm is also available through its own F-Droid repository. It is not listed in the main F-Droid repository.

1. Install and open "F-Droid" (https://f-droid.org/).

2. Open Settings → Repositories.

3. Add this repository URL:
   
   "https://globaltechinfo.github.io/RedTerm/fdroid/repo"

4. Refresh the repository list.

5. Find and install RedTerm.

The project's repository provides the same signed APK as the GitHub release, allowing updates in place.

Updating RedTerm

GitHub installation

1. Open the "latest release" (https://github.com/GlobalTechInfo/RedTerm/releases/latest).
2. Download the newer APK.
3. Install it over the existing application.

F-Droid installation

Refresh the project's repository and install the offered update.

Use the same distribution channel when updating where possible. Android may reject an APK if its signing identity does not match the installed application.

After installation

On first launch, RedTerm opens its setup screen, where you can choose a Linux distribution.

You can also open the Android device shell without installing a Linux distribution.

Continue to:

- "First Launch and Setup" (First-Launch-and-Setup)
- "Your First Linux Session" (Your-First-Linux-Session)

Troubleshooting installation

Android says the APK cannot be installed

- Confirm that the APK download completed.
- Check that your Android version meets the minimum requirement.
- Make sure you are installing an APK compatible with your device.
- If updating, verify that the signing identity matches the installed version.

The application does not appear after installation

Check the Android launcher and the device's application settings.

Installation from F-Droid does not appear

- Confirm that the custom repository URL was entered correctly.
- Refresh repository metadata.
- Check your internet connection.

If the problem persists, report it through "GitHub Issues" (https://github.com/GlobalTechInfo/RedTerm/issues), including your Android version and the installation method.

---

"Back to Wiki Home" (Home)