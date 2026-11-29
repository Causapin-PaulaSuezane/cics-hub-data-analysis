<div align="center">
<h1>Department Organization Portal</h1>
</div>
<p align="center">
  A centralized campus portal designed to connect CICS students with their department organizations, announcements, events, and activities.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?style=for-the-badge&logo=android&logoColor=white" />
</p>

---

## 📖 About the Project

The **Department Organization Portal** is a mobile application developed for the **College of Informatics and Computing Studies (CICS)**. It serves as a centralized platform where students can discover organization activities, stay updated with announcements, explore student organizations, and keep track of important campus activities.

The application also provides organization officers with tools to manage announcements, maintain organization profiles, and monitor student engagement.

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>🎓 Student Features</h3>
      <ul>
        <li>Student registration and authentication</li>
        <li>Campus announcement feed</li>
        <li>Organization browsing</li>
        <li>Event and announcement details</li>
        <li>Personal activity checklist</li>
        <li>In-app announcement alerts</li>
        <li>Profile management</li>
      </ul>
    </td>
    <td width="50%">
      <h3>👨‍💼 Officer Features</h3>
      <ul>
        <li>Organization dashboard</li>
        <li>Create and manage announcements</li>
        <li>Edit and archive posts</li>
        <li>Organization profile management</li>
        <li>Student member directory</li>
        <li>Student engagement statistics</li>
      </ul>
    </td>
  </tr>
</table>

## 🏢 Supported Organizations

The portal currently supports four CICS organizations:

| Organization | Description |
|---|---|
| JPCS | Junior Philippine Computer Society |
| ACCESS | Association of Computer Science Students |
| INTESS | Information Technology Society |
| CICS SC | College of Informatics and Computing Studies Student Council |

### Program-Based Organization Access

Organization visibility is determined by the student's academic program.

| Academic Program | Available Organizations |
|---|---|
| BSIT | JPCS, INTESS, CICS SC |
| BSCS | JPCS, ACCESS, CICS SC |
| Officers | All organizations |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application framework |
| Dart | Primary programming language |
| Supabase Auth | User authentication |
| Supabase PostgreSQL | Database management |
| Supabase Realtime | Live data updates |
| Google Fonts | Application typography |
| url_launcher | External link handling |

## 📂 Project Structure

```text
dept-org-portal/
│
├── assets/
│   └── images/
│
├── lib/
│   ├── main.dart
│   │
│   ├── models/
│   │   └── Application data models
│   │
│   ├── screens/
│   │   └── Application screens
│   │
│   ├── services/
│   │   └── Supabase integration
│   │
│   └── widgets/
│       └── Reusable UI components
│
├── test/
├── pubspec.yaml
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- A configured [Supabase](https://supabase.com/) project

### 1. Clone the Repository

```bash
git clone https://github.com/yeloooooooooooooo/dept-org-portal.git
```

### 2. Navigate to the Project Directory

```bash
cd dept-org-portal
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Configure Supabase

Configure your Supabase project URL and publishable key in the application's initialization in `lib/main.dart`.

Make sure your Supabase project has the required tables, database functions, authentication settings, and Row Level Security (RLS) policies.

**Required Database Resources:**

- `profiles`
- `campus_posts`
- `student_tasks`
- `org_profiles`
- `get_org_task_completion_counts` (RPC function)

### 5. Run the Application

```bash
flutter run
```

## 💻 Development Commands

| Command | Description |
|---|---|
| `flutter pub get` | Install project dependencies |
| `flutter run` | Run the application |
| `flutter analyze` | Analyze code for potential issues |
| `flutter test` | Execute project tests |
| `dart format lib` | Format Dart source files |

## 🔐 Security Considerations

- Use Supabase Row Level Security to protect user and organization data.
- Restrict officer-specific operations to authorized accounts.
- Never expose Supabase service-role keys in the client application.
- Use secure authentication and database access policies.

## 🤝 Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## 📄 License

No license has been specified for this repository yet.

---

<p align="center">
  <b>Department Organization Portal</b><br/>
  Connecting Students. Empowering Organizations. Strengthening Campus Communities.
</p>

<p align="center">
  Developed for the College of Informatics and Computing Studies (CICS).
</p>