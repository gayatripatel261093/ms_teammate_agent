# MS TeamMate — Enterprise AI Productivity Agent

MS TeamMate is a high-utility, decoupled cross-platform mobile application built using **Flutter (Dart)** and powered by **GitHub Models (GPT-4o)**. Designed specifically for large enterprise organizations like Microsoft, the application serves as an internal productivity companion that mitigates information overload and meeting fatigue.

## 🚀 Key Features

* **Premium Microsoft Launcher Splash**: Implements an enterprise-grade startup animation layer (`MSLauncherSplashScreen`) utilizing smooth alpha-fade vectors and linear system progress parameters based on Microsoft's Fluent UI palette.
* **Meeting Scrum Summarizer**: Instantly parses lengthy, unorganized chat or meeting logs into precise corporate action points: 📅 Deadlines, 🚨 Blockers, and ✅ Action Items.
* **Automated Code Reviewer**: Evaluates localized code snippets against security compliance metrics and architectural standards (e.g., catching unhandled async operations or exposed tokens).
* **Target Region Localization Selector**: Embedded inline dynamic dropdown action bar enabling contextual agent outputs across global Microsoft regions in **EN, HI (Hinglish), ES, and JA**.
* **Type-Safe Architecture**: Fully split production codebase leveraging isolated layers for `Models`, `Services` (API), and `Screens` (UI).
* **Gemini-Style Interaction**: Implements modern intuitive long-press triggers to instantaneously copy threads directly to the system clipboard with tactile floating notification feedback.

## 📂 Architecture Directory Tree

The project strictly follows industrial structural design separation guidelines:
```text
lib/
│
├── models/
│   └── chat_message.dart       # Strict type data structures for thread safety
│
├── services/
│   └── github_service.dart     # Centralized GitHub Models REST API interface
│
├── screens/
│   └── dashboard_screen.dart   # Microsoft-themed corporate presentation layout
│   └── splash_screen.dart       # Fluid fade-animated premium startup layer
│
└── main.dart                   # Application bootstrap layer with SSL overrides
```

## 🛠️ Installation & Setup Instructions

### Prerequisites
* Flutter SDK (Latest Stable Channel)
* Dart SDK

### Steps to Run Locally

1. **Clone the Repository**
   ```bash
   git clone https://github.com
   cd ms_teammate_agent
   ```

2. **Install Package Dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Authentication Token**
   For security compliance, the production branch code keeps credentials blank. Open `lib/services/github_service.dart` and insert your personal GitHub Token inside the `_githubToken` field:
   ```dart
   final String _githubToken = "YOUR_PERSONAL_GITHUB_TOKEN_HERE";
   ```

4. **Compile and Run the Application**
   ```bash
   flutter run
   ```

## 🧪 System Quality Verification
Verify the structural health and codebase warnings by running the built-in analysis metrics:
```bash
flutter analyze
flutter test
```
