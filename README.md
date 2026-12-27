[English](README.md) | [فارسی](README.fa.md)

# Contacts

![Flutter](https://img.shields.io/badge/Flutter-3.50.0-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.5%20%3C4.0.0-0175C2?logo=dart&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

A Persian-language online phonebook built with Flutter. The app stores contacts on a remote REST API, checks network connectivity before syncing, and gates access behind a one-time, device-bound activation screen.

## Screenshots

| Activation Screen | Device Code Copied | Empty Home Screen |
| :---: | :---: | :---: |
| <img src="assets/screenshots/Activate_Screen.png" width="200" alt="Activation screen showing device ID and activation code input"/> | <img src="assets/screenshots/Activate_Screen(1).png" width="200" alt="Success dialog confirming the device ID was copied"/> | <img src="assets/screenshots/Home_Screen.png" width="200" alt="Home screen before contacts are loaded"/> |

| Contacts List | Add Contact | Edit Contact |
| :---: | :---: | :---: |
| <img src="assets/screenshots/Home_Screen(1).png" width="200" alt="Home screen listing saved contacts with edit actions"/> | <img src="assets/screenshots/Add_Screen.png" width="200" alt="Form for adding a new contact"/> | <img src="assets/screenshots/Edit_Screen.png" width="200" alt="Form for editing an existing contact"/> |

## Key features

- **Remote CRUD operations:** Fetches, creates, updates, and deletes contacts against a REST endpoint (`GET`, `POST`, `PUT`, `DELETE`).
- **Quick list actions:** Tap the floating button to add a contact, tap the pencil icon on any row to edit it, press and hold a contact row to delete it, or use the top-right refresh button to reload the list.
- **Device-bound activation:** Reads the device identifier (`androidInfo.id` on Android, `identifierForVendor` on iOS), copies it to the clipboard on tap, and validates the entered activation code against the `SHA-512/256` hash of that ID. Activation state is saved locally with `SharedPreferences`.
- **Connectivity monitoring:** Listens to Wi-Fi and mobile data changes and alerts the user with a dialog when the device goes offline.
- **Persian UI and responsive text sizing:** Uses the bundled `IRANSans` font (`assets/fonts/Iransans.ttf`) and scales typography across mobile and wider screens via a `BuildContext` extension.

## Tech stack and architecture

The codebase uses a flat, layer-based layout under `lib/`. State is handled with Flutter's built-in `StatefulWidget` (`setState`), `FutureBuilder` for reading the persisted activation flag at startup, and a static in-memory `Network.contacts` list without external state management libraries.

```text
lib/
├── main.dart                     # App entry point, theme setup, and activation check
├── models/
│   └── contact.dart              # Contact model with JSON serialization
├── screens/
│   ├── license_screen.dart       # Device ID lookup, clipboard copy, and SHA-512/256 activation
│   ├── home_screen.dart          # Contacts list, manual refresh, and long-press delete
│   └── add_edit_screens.dart     # Shared validated form for creating and editing contacts
├── utils/
│   ├── network.dart              # REST client (GET/POST/PUT/DELETE) and connectivity listener
│   └── responsive.dart           # BuildContext extension for screen width and height
└── widgets/
    ├── my_button_widget.dart     # Full-width styled ElevatedButton
    └── my_textfiled_widget.dart  # Validated TextFormField wrapper
```

### Main dependencies

| Package | Role in the project |
| --- | --- |
| `http` | Sends `GET`, `POST`, `PUT`, and `DELETE` requests to the contacts API |
| `connectivity_plus` | Monitors Wi-Fi and mobile connectivity state |
| `device_info_plus` | Reads Android and iOS device identifiers for the activation flow |
| `crypto` | Computes the `SHA-512/256` digest used to verify activation codes |
| `shared_preferences` | Stores the `isActive` boolean flag locally after activation |
| `quickalert` | Displays success and offline error alert dialogs |
| `material_ui` | Provides Material UI widgets and theming |

## Getting started

### Prerequisites

- Flutter SDK (`3.50.0` or compatible; Dart SDK `>=3.0.5 <4.0.0`)
- Android Studio or Xcode for running on an emulator or physical device
- JDK 17 or newer (Android build is configured with Gradle `9.5.0`, AGP `9.3.1`, and Kotlin `2.4.20`)

### Installation and running

1. Clone the repository:

```bash
git clone https://github.com/mehrshadkhv/Contacts.git
cd Contacts
```

2. Install Dart and Flutter dependencies:

```bash
flutter pub get
```

3. Run the application on a connected device or emulator:

```bash
flutter run
```

This project does not use `build_runner` or generated Dart files, so no code-generation step is required.

### Notes on activation and API configuration

- **Activation during local testing:** On first launch, the app opens the activation screen and displays your device ID in the top field. Tap that field to copy it, hash the string with `SHA-512/256`, and enter the resulting hex digest as the activation code.
- **Backend endpoint:** The REST API base URL is defined in `lib/utils/network.dart` (`Network.url` and `Network.urlwhithId`). Update those URLs if you want to connect the app to your own backend.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
