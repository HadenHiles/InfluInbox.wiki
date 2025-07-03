## 🟢 Phase 1: Project & Environment Setup

- [x] **Create & Initialize Project Repo**
    - [x] Create GitHub repo `InfluInbox` (manual or via command).
    - [x] Ask Copilot:  
      `"Create a new Flutter 3.x project named influinbox with null safety and Riverpod for state management."`
    - [x] Ask Copilot:  
      `"Initialize the repo with a standard .gitignore, README.md, and MIT license."`

- [x] **Set Up Firebase Project & Services**
    - [x] Create Firebase project `InfluInbox` via [Firebase Console](https://console.firebase.google.com/)
    - [x] Enable: Authentication, Firestore, Storage, Functions, Hosting, Cloud Messaging.
    - [x] If unsure:  
      `"Give me step-by-step instructions to set up a Firebase project with Auth, Firestore, Storage, Functions, Hosting, and Cloud Messaging for a Flutter app."`
    - [x] Download config files (`google-services.json`, `GoogleService-Info.plist`, web config).

- [x] **Configure Firebase in Flutter**
    - [x] Ask Copilot:  
      `"Add firebase_core, firebase_auth, cloud_firestore, firebase_storage, firebase_functions, firebase_messaging, firebase_app_check, and firebase_appauth to pubspec.yaml."`
    - [x] Ask Copilot:  
      `"Generate setup code to initialize Firebase for Android, iOS, and web in Flutter. Show platform-specific notes for config files."`
    - [x] Place downloaded config files in their respective platform folders.

- [x] **Enable Google & Microsoft OAuth2 Apps**
    - [x] Register Google OAuth2 app (Gmail) and Microsoft OAuth2 app (Outlook).
    - [x] Add redirect URIs (Firebase function URLs).
    - [x] If unsure:  
      `"Give me detailed steps to register OAuth2 apps for Google (Gmail) and Microsoft (Outlook) for use with Firebase Authentication."`
    - [x] Store client IDs/secrets securely for backend config.

- [ ] **Project Structure & Boilerplate**
    - [ ] Ask Copilot:  
      `"Set up recommended project folders: /lib/features, /lib/services, /lib/models, /lib/providers, /lib/widgets, /lib/utils."`
    - [ ] Ask Copilot:  
      `"Add go_router for navigation and show basic router config."`
    - [ ] Ask Copilot:  
      `"Add basic Riverpod provider for Auth state."`

---

## 🟠 Phase 1.5: Branding & Theme System

- [ ] **Create a Theme Screen / Design System Showcase**
    - [ ] Ask Copilot:  
      `"Create a /lib/features/theme/theme_screen.dart page that displays all major widgets, buttons, text styles, inputs, cards, and color swatches used in the app."`
    - [ ] Ask Copilot:  
      `"Set up theme extensions for colors, typography, and component shapes. Make them easily editable in one place."`
    - [ ] Use this screen to tweak and preview branding, app colors, text, buttons, and general UI identity before wider implementation.
    - [ ] Add a navigation route to access Theme Screen from the app menu or splash page.

---

## 🟡 Phase 2: Core Feature Development

- [ ] **Smart Email Sync (OAuth2 + Sync Jobs)**
    - [ ] Ask Copilot:  
      `"Set up Firebase Callable Function in Node.js to handle OAuth2 login with Gmail and Outlook, securely storing tokens in Firestore (encrypted)."`
    - [ ] Ask Copilot:  
      `"Write scheduled Cloud Function to pull latest emails every 5 min and categorize them with simple keyword rules."`
    - [ ] Ask Copilot:  
      `"Write Flutter UI for connecting an account, triggering OAuth2, and showing inbox list with filters for Deals, Negotiation, Deliverables, Spam."`
    - [ ] If API setup fails:  
      `"Show me how to set up Gmail and Outlook API credentials, and required OAuth2 scopes for read/send access."`

- [ ] **AI Reply Assistant**
    - [ ] Ask Copilot:  
      `"Create Cloud Function that calls OpenAI/Gemini API, passing email thread and user’s saved tone/rate card from Firestore."`
    - [ ] Ask Copilot:  
      `"In Flutter, add onboarding step to set preferred reply tone and upload a sample email."`
    - [ ] Ask Copilot:  
      `"Build Compose Reply UI: show AI suggestion, allow edits, and send via backend function."`

- [ ] **Contract Summary (AI Parsing)**
