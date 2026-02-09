---
description: How to run tests for the Maccy project
---

# Running Tests

Follow these steps to run the test suite for Maccy.

## Test Files

The project includes the following test files in `MaccyTests/`:

- `ClipboardTests.swift` - Tests for clipboard monitoring functionality
- `HistoryTests.swift` - Tests for history management
- `HistoryItemTests.swift` - Tests for individual history items
- `HistoryDecoratorTests.swift` - Tests for history decorator patterns
- `SearchTests.swift` - Tests for search functionality
- `SorterTests.swift` - Tests for sorting logic
- `ColorImageTests.swift` - Tests for color image handling

## Running All Tests

### Using xcodebuild

// turbo
```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS'
```

### Using the Test Plan

The project includes a test plan `Maccy.xctestplan`:

```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -testPlan Maccy -destination 'platform=macOS'
```

## Running Specific Tests

### Run a Specific Test Class

```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS' -only-testing:MaccyTests/ClipboardTests
```

### Run a Specific Test Method

```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS' -only-testing:MaccyTests/ClipboardTests/testSpecificMethod
```

## UI Tests

UI tests are located in `MaccyUITests/`. To run UI tests:

```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS' -only-testing:MaccyUITests
```

## Test Output

Test results will be displayed in the terminal. For more detailed output, add the `-resultBundlePath` option:

```sh
xcodebuild test -project Maccy.xcodeproj -scheme Maccy -destination 'platform=macOS' -resultBundlePath ./TestResults
```
