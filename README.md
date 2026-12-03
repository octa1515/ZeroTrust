# Zero Trust

**Zero Trust** is an Android application designed to screen incoming phone calls and block calls from numbers that are not saved in the user's contacts.

## Download

**[Download Zero Trust v1.0.0 (APK)](https://github.com/octa1515/ZeroTrust/releases/download/v1.0.0/app-release.apk)**

Download the latest stable release from the [Releases](https://github.com/octa1515/ZeroTrust/releases) page.

## F-Droid Repository

Zero Trust is also available through an independent F-Droid-compatible repository. This is a third-party repository and is not part of the official F-Droid repository.

Repository URL: https://octa1515.github.io/ZeroTrust-FDroid-Repo/repo


## Support the Project

If you find Zero Trust useful and want to support its development, you can make a donation in Monero (XMR).

**Monero (XMR) — Cake Wallet**

Wallet address:

`84NSiWbfQndNer7mM8Ley29LYMpRyUj7AS6YkBzuJpfkgPYGXkwatdqgno65FZvuzCQovdydnNyuvRs4cTKcMwrT8nDLPTS`

Thank you for supporting the project!


## Overview

Zero Trust uses Android's Call Screening Service to filter incoming calls based on the user's contact list.

The application features an animated spiral that acts as a visual indicator of the call screening status.

## Features

- Incoming call screening.
- Contact-based call filtering.
- Automatic rejection of calls from numbers not saved in contacts.
- Animated spiral indicating the current application status.
- Enable and disable call screening by tapping the π (Pi) symbol.
- Minimalist dark user interface.
- Built with Kotlin and Jetpack Compose.

## Visual Indicator and Controls

The animated spiral represents the current call screening status:

- **Spiral rotating:** Call screening is enabled and the application is active.
- **Spiral inactive:** Call screening is disabled.

The π (Pi) symbol in the center of the screen is the main control.

Tap the π symbol to enable or disable call screening.

The spiral's animation changes automatically to reflect the current status.

## How It Works

When call screening is enabled:

1. The application receives information about an incoming call through Android's Call Screening Service.
2. The caller's number is checked against the device's contacts.
3. If the number is found in contacts, the call is allowed.
4. If the number is not found, the call is rejected.

When call screening is disabled, incoming calls are allowed without contact-based filtering.

## Requirements

- Android device.
- Contacts permission.
- Android Call Screening role granted to Zero Trust.

## Installation and Setup

1. Install the application on your Android device.
2. Open Zero Trust.
3. Grant permission to access contacts.
4. Assign the Android Call Screening role to the application.
5. Tap the π symbol to enable call screening.

## Build from Source

1. Clone the repository:

   ```bash
   git clone https://github.com/octa1515/ZeroTrust.git
   ```

2. Open the project in Android Studio.
3. Allow Gradle to synchronize the project.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Install the generated APK on your Android device.

## Technology Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose
- **Platform:** Android
- **Call Filtering:** Android Call Screening Service
- **Build System:** Gradle

## Project Information

| Property | Value |
|---|---|
| Project | Zero Trust |
| Package | `com.zerotrust` |
| Platform | Android |
| License | MIT |

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Development Status

Zero Trust is under active development.
