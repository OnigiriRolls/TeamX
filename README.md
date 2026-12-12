# TeamX

An Android application for student team formation: users create teams, publish the skills or requirements they are looking for, browse other teams, and share team pages through QR codes.

> **Project status:** This repository is an academic project. The original Firebase backend (Authentication and Realtime Database) has been intentionally disabled and is no longer operational. Running the application with full functionality requires configuring a new Firebase backend.

---

## 1. Features

| Feature             | Description                                                                  |
|---------------------|------------------------------------------------------------------------------|
| User Authentication | Email/password registration, login and logout using Firebase Authentication. |
| Team Management     | Create teams, manage team details, and leave or delete teams.                |
| Team Discovery      | Browse and search teams by name or required skills.                          |
| QR Code Integration | Generate and scan QR codes to access team details.                           |
| Applications        | View submitted and received team applications (read-only).                   |

---

## 2. Screenshots

### Login
![Login](docs/screenshots/01-login.png)

### Team Management
![My Teams](docs/screenshots/02-my-teams.png)

![All Teams](docs/screenshots/03-all-teams.png)

![Create Team](docs/screenshots/04-create-team.png)

![Team Details](docs/screenshots/05-team-details.png)

![Applications](docs/screenshots/07-applications.png)

![QR Code](docs/screenshots/06-qr-code.png)

---

## 3. Technologies Used

| Category     | Technology                                          |
|--------------|-----------------------------------------------------|
| Language     | Java                                                |
| Platform     | Android                                             |
| UI           | XML layouts, AndroidX, Material Components          |
| Backend      | Firebase Authentication, Firebase Realtime Database |
| QR Code      | ZXing                                               |
| Build System | Gradle                                              |

---

## 4. Implementation Overview

Activity-based architecture using XML layouts and a shared BaseActivity for common functionality and navigation.

```
app/src/main/java/com/szi/teamx/
├── MainActivity.java              # Login and session check
├── RegisterActivity.java          # Account creation
├── BaseActivity.java              # Shared auth, navigation, QR, and logout logic
├── MyTeamsActivity.java           # User's teams (member and owner)
├── AllTeamsActivity.java          # Team discovery and search
├── AddTeamActivity.java           # Team creation form
├── TeamInfoActivity.java          # Team details, QR, delete/leave
├── MyApplicationsActivity.java    # Application overview screens
├── TeamXApplication.java          # Firebase initialization
├── model/                         # Team, User, application, and requirement models
├── ui/                            # ListView/GridView adapters
└── utils/                         # Validation, loading dialog, QR generation
```

---