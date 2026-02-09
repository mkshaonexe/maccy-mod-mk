---
description: How to build the Maccy project using Xcode
---

# Building Maccy

Follow these steps to build the Maccy clipboard manager for macOS.

## Prerequisites

- macOS Sonoma 14 or higher
- Xcode 15 or higher
- Command Line Tools installed

## Build Steps

### 1. Open Terminal in Project Directory

Navigate to the Maccy project root directory.

### 2. Build Using xcodebuild

// turbo
```sh
xcodebuild -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS' build
```

### 3. Build for Release (Optional)

For a release build with optimizations:

```sh
xcodebuild -project Maccy.xcodeproj -scheme Maccy -configuration Release -destination 'platform=macOS' build
```

## Opening in Xcode

To open the project in Xcode for development:

```sh
open Maccy.xcodeproj
```

## Troubleshooting

### Code Signing Issues

If you encounter code signing errors, you may need to:
1. Open `Maccy.xcodeproj` in Xcode
2. Go to Signing & Capabilities
3. Select your development team
4. Disable automatic signing if needed for local builds

### Missing Dependencies

The project uses Swift Package Manager for dependencies:
- Defaults
- KeyboardShortcuts
- Sparkle
- Sauce

Dependencies should resolve automatically when building.
