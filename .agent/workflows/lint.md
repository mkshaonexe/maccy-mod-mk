---
description: How to run SwiftLint for code quality checks
---

# Linting with SwiftLint

The Maccy project uses SwiftLint for code quality and style enforcement.

## Configuration

The project uses `.swiftlint.yml` in the root directory for SwiftLint configuration.

## Running SwiftLint

### Check for Issues

// turbo
```sh
swiftlint lint
```

### Auto-fix Issues

```sh
swiftlint lint --fix
```

### Lint Specific Files

```sh
swiftlint lint Maccy/Clipboard.swift
```

## Installing SwiftLint

If SwiftLint is not installed:

### Using Homebrew

```sh
brew install swiftlint
```

### Using Mint

```sh
mint install realm/SwiftLint
```

## Common Lint Rules

The project enforces the following common rules:

- Line length limits
- Trailing whitespace removal
- Proper indentation
- Cyclomatic complexity checks
- Force unwrap warnings

## Disabling Rules Inline

When necessary, you can disable rules inline:

```swift
// swiftlint:disable:next line_length
let veryLongLine = "..."

// swiftlint:disable cyclomatic_complexity
func complexFunction() { }
// swiftlint:enable cyclomatic_complexity
```

## Integration with Xcode

SwiftLint can be integrated into the Xcode build process. Check the Build Phases in the Xcode project for any existing SwiftLint run script.
