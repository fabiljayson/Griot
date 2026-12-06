# Griot — African Cultural Heritage Platform

Griot is a Flutter + Django project exploring digital storytelling and the preservation of African cultural heritage. The repository contains a cross-platform client, a Django REST backend and UI reference captures.

> **Status:** Development project. This README describes the code and structure currently visible in the repository; it does not claim production readiness or independently validated end-to-end behavior.

## What is in the repository

- `client/` — Flutter application
- `server/` — Django backend and API
- `UI model/` — visual reference screenshots
- `docs/` — project documentation and supporting material

The client code includes authentication and registration screens, story browsing and detail views, QR scanning/management, an admin dashboard and an About screen. The story browser includes category and region filters.

## Technology

| Layer | Technology |
|---|---|
| Client | Flutter / Dart |
| Client state | flutter_bloc |
| Networking | Dio |
| Local secure storage | flutter_secure_storage |
| Offline/local data | sqflite |
| QR | mobile_scanner, qr_flutter |
| Media | just_audio, video_player, flutter_tts |
| Error reporting | Sentry |
| Backend | Django 5.x |
| API | Django REST Framework |
| Authentication | Simple JWT |
| Backend media | Pillow, BlurHash |
| Notifications/integrations | Firebase Admin SDK |

The exact client dependencies are declared in `client/pubspec.yaml`; backend dependencies are declared in `server/requirements.txt`.

## Requirements

- Flutter SDK with Dart compatible with `client/pubspec.yaml` (`^3.12.0`)
- Python 3.10+ (use a currently supported Python release compatible with the selected Django version)
- pip

## Run locally

### Backend

```bash
cd server
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

### Flutter client

In another terminal:

```bash
cd client
flutter pub get
flutter run
```

Configure the API base URL for the address reachable from your emulator or device. Do not assume that `127.0.0.1` on a physical phone points to your development computer.

## Configuration

Review the backend settings and client API configuration before running the application. Supply credentials and integration values through environment variables or a local, untracked environment file. Do not commit production secrets, Sentry DSNs, Firebase service-account files, JWT signing keys or user data.

## Security and privacy

- Storytelling platforms may contain user-generated content and personal data; validate uploaded files and sanitize rendered content.
- Protect authentication endpoints, enforce authorization on every privileged API operation and configure CORS narrowly.
- Use HTTPS outside local development, secure token storage and server-side validation.
- Treat any committed SQLite database as untrusted until its contents have been checked for personal or production data. The repository currently contains `server/db.sqlite3`; review it before distributing this repository further.
- Configure Sentry and Firebase using environment-specific credentials, not committed secrets.

## Validation

No successful build, migration, API integration test, device test or security audit is claimed by this README. Run the relevant Django and Flutter checks in a clean environment before deployment.
