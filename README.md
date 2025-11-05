# Flexura App Releases

This repository is used to host the release builds of the Flexura application (mobile and desktop).

**DO NOT COMMIT SOURCE CODE TO THIS REPOSITORY.** This repository should only contain the compiled application binaries and installers.

## How to Create a New Release

Follow these steps to create a new release and make it available for download:

1.  **Build Your Application:**
    *   For the desktop application, run your build command (e.g., `npm run dist` in `newapp/desktop-app`). This will generate the `.exe`, `.dmg`, `.AppImage`, etc., files in the `dist` folder.
    *   For the mobile application, build your `.apk` (Android) and/or `.ipa` (iOS) files. (Note: iOS `.ipa` files are typically distributed via Apple App Store, but you might have other distribution methods).

2.  **Go to GitHub Releases:**
    *   Navigate to this repository on GitHub.
    *   Click on the "Releases" tab.
    *   Click "Draft a new release" (or "Create a new release").

3.  **Choose a Tag:**
    *   Create a new tag for your release (e.g., `v1.0.0`, `v1.0.1`). This should correspond to the version of your application.

4.  **Set Release Title:**
    *   Give your release a descriptive title (e.g., "Flexura App v1.0.0 - Initial Release").

5.  **Write Release Notes:**
    *   Add a description of the changes, new features, and bug fixes included in this release.

6.  **Upload Assets:**
    *   Drag and drop (or select) the compiled application files (e.g., `FlexuraSetup.exe`, `FlexuraApp.dmg`, `FlexuraApp.AppImage`, `FlexuraApp.apk`) into the "Attach binaries by dropping them here or selecting them" box.

7.  **Publish Release:**
    *   Once all files are uploaded and details are filled, click "Publish release".

## Download Links

Your website (Flexura.in) will automatically link to the latest release assets using URLs like:

*   Windows: `https://github.com/raunak711/flexura-app/releases/latest/download/FlexuraSetup.exe`
*   macOS: `https://github.com/raunak711/flexura-app/releases/latest/download/FlexuraApp.dmg`
*   Linux: `https://github.com/raunak711/flexura-app/releases/latest/download/FlexuraApp.AppImage`
*   Android: `https://github.com/raunak711/flexura-app/releases/latest/download/FlexuraApp.apk`

Make sure the filenames you upload to the GitHub Release match the filenames in these URLs.
