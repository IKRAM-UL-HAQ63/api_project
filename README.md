# REST API Integration App

A Flutter and Dart project focused on integrating REST APIs, fetching data from remote services, handling API responses, and displaying dynamic data in a mobile application.

## Features

- Fetch and display data from REST APIs using HTTP GET requests
- Populate dropdowns and lists from API responses
- Parse JSON responses with and without model classes
- Send data to an API using HTTP POST requests (sign-up form example)
- Select and upload an image from the device
- Loading indicator while requests are in progress

## Tech Stack

- **Framework:** Flutter
- **Language:** Dart
- **Networking:** http
- **Packages:** image_picker, modal_progress_hud_nsn, cupertino_icons

## Project Structure

```text
lib/
├── Get_API/    # GET request examples (dropdown, with/without models)
├── Models/     # JSON model classes (Posts, Users, Products, Dropdown)
├── Post_API/   # POST request examples (sign-up, image upload)
└── main.dart   # App entry point
```

## Screenshots

| Dropdown Selected | Dropdown Open | Dropdown Scrolled |
| --- | --- | --- |
| ![Dropdown Selected](screenshots/dropdown-selected.png) | ![Dropdown Open](screenshots/dropdown-open.png) | ![Dropdown Scrolled](screenshots/dropdown-scrolled.png) |

## Getting Started

```bash
git clone https://github.com/IKRAM-UL-HAQ63/api_project.git
cd api_project
flutter pub get
flutter run
```

## Author

**IKRAM UL HAQ** — Frontend Engineer at MUX-STUDIO

- GitHub: https://github.com/IKRAM-UL-HAQ63
- LinkedIn: https://www.linkedin.com/in/ikram-ul-haq3/
