---
description: How to add a new feature to the Maccy project
---

# Adding a New Feature

This guide explains how to add new features to the Maccy clipboard manager.

## Project Structure

```
Maccy/
├── AppDelegate.swift          # App lifecycle management
├── Clipboard.swift            # Clipboard monitoring
├── Views/                     # SwiftUI views (70+ files)
├── Settings/                  # Preferences and settings (255+ files)
├── Extensions/                # Swift extensions (22 files)
├── Models/                    # Data models
├── Observables/               # Observable objects for state
├── Intents/                   # Siri/Shortcuts intents
└── [language].lproj/          # Localization files (30+ languages)
```

## Step 1: Plan Your Feature

1. Identify which components need modification
2. Determine if new files are needed
3. Check if localization is required

## Step 2: Add Swift Files

### For Views
Add new SwiftUI views to `Maccy/Views/`:

```swift
import SwiftUI

struct MyNewView: View {
    var body: some View {
        // Your view code
    }
}
```

### For Settings/Preferences
Add to `Maccy/Settings/`:
- Use `@Default` property wrapper from the Defaults package
- Add new keys to the appropriate settings file

### For Business Logic
Add standalone Swift files to `Maccy/`:
- Follow the existing singleton pattern (e.g., `Clipboard.shared`)
- Use `@MainActor` for UI-related code

## Step 3: Update Core Data (If Needed)

If your feature requires persistent storage:

1. Open `Maccy/History.xcdatamodeld` or `Maccy/Storage.xcdatamodeld`
2. Add new entities or attributes
3. Generate NSManagedObject subclasses
4. Create a new model version for migrations

## Step 4: Add Localization

### Add New Strings

1. Open `Maccy/en.lproj/Localizable.strings`
2. Add your new string:
   ```
   "my_new_feature" = "My New Feature";
   ```
3. Use in code:
   ```swift
   Text("my_new_feature")
   ```

### Using BartyCrouch

The project uses BartyCrouch for localization management (`.bartycrouch.toml`):

```sh
bartycrouch update
```

## Step 5: Add Settings UI (If Needed)

1. Add a new preference key in Settings
2. Create a SwiftUI settings view
3. Add it to the appropriate settings tab

## Step 6: Write Tests

Add tests to `MaccyTests/`:

```swift
import XCTest
@testable import Maccy

class MyFeatureTests: XCTestCase {
    func testMyFeature() {
        // Test code
    }
}
```

## Step 7: Update Documentation

1. Update `README.md` if the feature is user-facing
2. Add keyboard shortcuts documentation if applicable

## Common Patterns

### Using Defaults for Settings

```swift
import Defaults

extension Defaults.Keys {
    static let myNewSetting = Key<Bool>("myNewSetting", default: false)
}

// Usage
if Defaults[.myNewSetting] {
    // Feature enabled
}
```

### Keyboard Shortcuts

```swift
import KeyboardShortcuts

extension KeyboardShortcuts.Name {
    static let myAction = Self("myAction")
}
```

### Notifications

```swift
Notifier.notify(body: "Action completed", sound: .knock)
```
