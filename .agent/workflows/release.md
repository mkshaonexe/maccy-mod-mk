---
description: How to create a release for the Maccy project
---

# Release Process

This guide explains how to create a new release for Maccy.

## Pre-Release Checklist

- [ ] All tests pass
- [ ] SwiftLint produces no errors
- [ ] Localization is up to date
- [ ] README.md is updated
- [ ] Version number is bumped

## Step 1: Update Version Number

1. Open `Maccy.xcodeproj` in Xcode
2. Select the Maccy target
3. Go to General tab
4. Update:
   - **Version** (e.g., 2.1.0)
   - **Build** (increment for each build)

Or update via command line in `Info.plist`:
```sh
/usr/libexec/PlistBuddy -c "Set :CFBundleShortVersionString 2.1.0" Maccy/Info.plist
/usr/libexec/PlistBuddy -c "Set :CFBundleVersion 123" Maccy/Info.plist
```

## Step 2: Build Release

```sh
xcodebuild -project Maccy.xcodeproj -scheme Maccy -configuration Release -destination 'platform=macOS' archive
```

## Step 3: Update Appcast

The project uses Sparkle for updates. Update `appcast.xml` with the new version:

```xml
<item>
    <title>Version 2.1.0</title>
    <sparkle:version>123</sparkle:version>
    <sparkle:shortVersionString>2.1.0</sparkle:shortVersionString>
    <pubDate>Mon, 01 Jan 2024 00:00:00 +0000</pubDate>
    <enclosure url="https://github.com/mkshaonexe/maccy-mod-mk/releases/download/v2.1.0/Maccy.zip"
               sparkle:edSignature="..."
               length="..."
               type="application/octet-stream"/>
</item>
```

## Step 4: Create GitHub Release

1. Tag the release:
   ```sh
   git tag -a v2.1.0 -m "Release version 2.1.0"
   git push origin v2.1.0
   ```

2. Create a release on GitHub with:
   - Release notes
   - The built `.app` or `.zip` file
   - The DMG installer (if applicable)

## Step 5: Sign the Release

For distribution outside the App Store, the app needs to be:

1. **Code signed** with a Developer ID certificate
2. **Notarized** with Apple

```sh
# Notarize the app
xcrun notarytool submit Maccy.zip --apple-id "your@email.com" --team-id "YOURTEAMID" --password "@keychain:AC_PASSWORD"

# Staple the ticket
xcrun stapler staple Maccy.app
```

## Post-Release

1. Announce the release
2. Monitor for issues from users
3. Update Homebrew formula if applicable:
   ```sh
   brew bump-cask-pr maccy --version 2.1.0
   ```
