# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MovieNewz is an iOS application built with SwiftUI targeting iOS 26.2+. The app uses SwiftUI Previews for development and follows modern Swift concurrency patterns with MainActor isolation.

## Build Configuration

**Building the project:**
```bash
xcodebuild -project MovieNewz.xcodeproj -scheme MovieNewz -configuration Debug build
```

**Building for release:**
```bash
xcodebuild -project MovieNewz.xcodeproj -scheme MovieNewz -configuration Release build
```

**Clean build:**
```bash
xcodebuild -project MovieNewz.xcodeproj -scheme MovieNewz clean build
```

## Project Structure

- `MovieNewz/` - Main source directory containing Swift files
  - `MovieNewzApp.swift` - App entry point using `@main` attribute
  - `ContentView.swift` - Root SwiftUI view
  - `Assets.xcassets/` - Asset catalog for images, colors, and app icons
- `MovieNewz.xcodeproj/` - Xcode project file (gitignored except project.pbxproj)

## Key Build Settings

- **Development Team:** HA286G3C35
- **Bundle Identifier:** com.MovieNewz.MovieNewz
- **Swift Version:** 6.0
- **Deployment Target:** iOS 26.2
- **Target Devices:** iPhone and iPad (TARGETED_DEVICE_FAMILY = "1,2")
- **Swift Concurrency:** Enabled with MainActor default isolation
- **SwiftUI Previews:** Enabled (ENABLE_PREVIEWS = YES)

## Development Notes

- The project uses SwiftUI Previews (`#Preview` macro) for rapid UI development
- Swift strict concurrency is enabled with `@MainActor` as the default actor isolation
- Asset symbols are auto-generated from the asset catalog
- Info.plist is auto-generated (GENERATE_INFOPLIST_FILE = YES)
- User script sandboxing is enabled

## Architecture

The app follows the standard SwiftUI app architecture:
- Single WindowGroup defined in MovieNewzApp
- ContentView serves as the root view
- No external dependencies or Swift Package Manager packages currently configured
