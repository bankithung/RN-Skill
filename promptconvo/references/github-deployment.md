# GitHub Setup & Deployment Guide

## Step 1: Git Initialization

```bash
# Inside project root
git init

# Create .gitignore FIRST (before any commits)
```

### .gitignore Template for RN CLI
```
# Dependencies
node_modules/

# React Native
.bundle/
*.jsbundle

# Android
android/app/build/
android/.gradle/
android/build/
android/captures/
android/local.properties
*.apk
*.aab

# iOS
ios/Pods/
ios/build/
ios/*.xcworkspace/xcuserdata
*.ipa

# Environment
.env
.env.local
.env.production

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Metro
.metro-health-check*

# Testing
coverage/

# Temporary
*.log
npm-debug.log*
yarn-error.log*
```

---

## Step 2: First Commit

```bash
git add .
git commit -m "Initial commit: [AppName] MVP"
```

---

## Step 3: Create GitHub Repository

### Option A: Using GitHub CLI (if installed)
```bash
# Check if gh is installed
gh --version

# Create repo (public or private)
gh repo create AppName --private --source=. --remote=origin --push
```

### Option B: Manual (for beginners)
```
Step 1: Open https://github.com in your browser
Step 2: Click the "+" icon (top right) > "New repository"
Step 3: Fill in:
        - Repository name: AppName
        - Description: [app description]
        - Public or Private: your choice
        - Do NOT check "Add README" (you already have one)
        - Do NOT add .gitignore (you already have one)
Step 4: Click "Create repository"
Step 5: Copy the commands shown under "push an existing repository":
```

```bash
git remote add origin https://github.com/YOUR_USERNAME/AppName.git
git branch -M main
git push -u origin main
```

---

## Step 4: README.md Template

Generate this README in the project root:

```markdown
# AppName

> One-line description of the app

## Screenshots

<!-- Add screenshots here after the app is polished -->
| Home | Profile | Feature |
|------|---------|---------|
| ![](screenshots/home.png) | ![](screenshots/profile.png) | ![](screenshots/feature.png) |

## Tech Stack

- **Framework**: React Native CLI (0.76+)
- **Language**: TypeScript
- **Navigation**: React Navigation 7
- **State**: Zustand
- **Backend**: Supabase (if applicable)
- **Forms**: React Hook Form + Zod

## Prerequisites

Before running this project, make sure you have:

- Node.js >= 18
- npm or yarn
- JDK 17
- Android Studio (with Android SDK, Emulator)
- Xcode (macOS only, for iOS builds)
- CocoaPods (macOS only)

## Getting Started

### 1. Clone the repository
\```bash
git clone https://github.com/YOUR_USERNAME/AppName.git
cd AppName
\```

### 2. Install dependencies
\```bash
npm install
\```

### 3. iOS setup (macOS only)
\```bash
cd ios && pod install && cd ..
\```

### 4. Environment setup
\```bash
cp .env.example .env
# Fill in the values in .env
\```

### 5. Run the app

**Android:**
\```bash
npx react-native run-android
\```

**iOS:**
\```bash
npx react-native run-ios
\```

## Project Structure

\```
src/
├── app/           # App entry and providers
├── components/    # Shared UI components
├── screens/       # Screen components
├── navigation/    # React Navigation setup
├── services/      # API and backend services
├── stores/        # Zustand state stores
├── hooks/         # Custom React hooks
├── utils/         # Utility functions
├── types/         # TypeScript interfaces
├── theme/         # Colors, typography, spacing
└── assets/        # Images, fonts, icons
\```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase anon/public key |

## Build for Production

### Android
\```bash
cd android
./gradlew assembleRelease
# APK: android/app/build/outputs/apk/release/app-release.apk
\```

### iOS
Open `ios/AppName.xcworkspace` in Xcode > Product > Archive

## License

MIT
```

**Note:** Replace all `\``` with actual triple backticks. The backslash escaping is to prevent markdown parsing issues in this reference file.

---

## Step 5: Verify Nothing is Missing

### Final Push Checklist
```
[ ] .gitignore is comprehensive (no node_modules, .env, builds)
[ ] .env.example exists with all keys (no values)
[ ] README.md is complete with setup instructions
[ ] All source files are committed
[ ] No secrets in committed files (check with: git log --all --full-history -- '*.env')
[ ] Package.json has correct name and version
[ ] android/app/build.gradle has correct applicationId
[ ] ios project has correct bundle identifier
```

### Push
```bash
git add .
git commit -m "Add README and project configuration"
git push origin main
```

---

## Step 6: Release Builds (Optional, Post-MVP)

### Android Signing
```
Step 1: Generate keystore
        keytool -genkeypair -v -storetype PKCS12 \
          -keystore my-upload-key.keystore \
          -alias my-key-alias \
          -keyalg RSA -keysize 2048 -validity 10000

Step 2: Place keystore in android/app/
Step 3: Add to android/gradle.properties:
        MYAPP_UPLOAD_STORE_FILE=my-upload-key.keystore
        MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
        MYAPP_UPLOAD_STORE_PASSWORD=***
        MYAPP_UPLOAD_KEY_PASSWORD=***

Step 4: Update android/app/build.gradle signingConfigs
Step 5: Build: cd android && ./gradlew bundleRelease
```

### Google Play Console
```
Step 1: Go to https://play.google.com/console
Step 2: Pay $25 one-time registration fee
Step 3: Create new app
Step 4: Fill in store listing
Step 5: Upload AAB file
Step 6: Submit for review
```

### Apple App Store
```
Step 1: Enroll in Apple Developer Program ($99/year)
Step 2: Open project in Xcode
Step 3: Product > Archive
Step 4: Distribute App > App Store Connect
Step 5: Go to App Store Connect > create new app
Step 6: Fill in app information
Step 7: Submit for review
```
