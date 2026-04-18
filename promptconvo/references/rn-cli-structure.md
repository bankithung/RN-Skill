# React Native CLI Project Setup & Structure

## Prerequisites Checklist

Before starting ANY RN CLI project, verify the user has:

```
[ ] Node.js >= 18 (check: node --version)
[ ] npm or yarn (check: npm --version)
[ ] JDK 17 (check: java -version)
[ ] Android Studio installed with:
    [ ] Android SDK (API 34+)
    [ ] Android SDK Build-Tools
    [ ] Android Emulator
    [ ] ANDROID_HOME env variable set
[ ] Xcode (macOS only, for iOS)
[ ] CocoaPods (macOS only: sudo gem install cocoapods)
[ ] VS Code or preferred editor
```

If anything is missing, guide step-by-step. Do NOT assume it's installed.

### Windows-Specific Setup

On Windows, additional steps are needed:

```
1. Install Chocolatey (package manager):
   Open PowerShell as Admin:
   Set-ExecutionPolicy Bypass -Scope Process -Force;
   [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
   iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

2. Install dependencies via Chocolatey:
   choco install -y nodejs-lts microsoft-openjdk17

3. Set ANDROID_HOME:
   - Open System Properties > Environment Variables
   - Add new System variable:
     Name: ANDROID_HOME
     Value: C:\Users\[YourUser]\AppData\Local\Android\Sdk
   - Add to PATH:
     %ANDROID_HOME%\platform-tools
     %ANDROID_HOME%\emulator
     %ANDROID_HOME%\tools
     %ANDROID_HOME%\tools\bin

4. Verify:
   node --version
   java -version
   echo %ANDROID_HOME%
```

### macOS-Specific Setup

```
1. Install Homebrew:
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

2. Install dependencies:
   brew install node watchman
   brew install --cask zulu@17  (JDK 17)

3. Install CocoaPods:
   sudo gem install cocoapods

4. Xcode: Install from App Store (required for iOS builds)
```

### Linux-Specific Setup

```
1. Install Node.js 18+:
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs

2. Install JDK 17:
   sudo apt install openjdk-17-jdk

3. Android Studio: Download from developer.android.com/studio
   Extract and run: ./studio.sh

4. Set ANDROID_HOME in ~/.bashrc:
   export ANDROID_HOME=$HOME/Android/Sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/platform-tools
```

---

## Project Initialization

```bash
# Create new project with TypeScript
npx @react-native-community/cli init AppName --template react-native-template-typescript

# Navigate into project
cd AppName

# Verify it runs
npx react-native run-android
# or on macOS:
npx react-native run-ios
```

Common first-run issues:
- `ANDROID_HOME not set` → Set in ~/.bashrc or ~/.zshrc
- `SDK location not found` → Create local.properties in android/ with sdk.dir path
- `Gradle build failed` → Check JDK version matches (must be 17)
- `Metro bundler crash` → Kill any existing Metro process

---

## Recommended Folder Structure

```
AppName/
├── src/
│   ├── app/
│   │   ├── App.tsx              # Root component with providers
│   │   └── providers.tsx        # Combined providers (Navigation, Theme, Auth)
│   │
│   ├── components/
│   │   ├── common/
│   │   │   ├── Button.tsx       # Reusable button (variants: primary, secondary, outline)
│   │   │   ├── Input.tsx        # Text input with label, error, icon support
│   │   │   ├── Text.tsx         # Themed text component
│   │   │   ├── Card.tsx         # Card wrapper
│   │   │   ├── Spacer.tsx       # Vertical/horizontal spacer
│   │   │   ├── SafeArea.tsx     # SafeAreaView wrapper
│   │   │   ├── LoadingOverlay.tsx
│   │   │   └── EmptyState.tsx   # Empty list/data state
│   │   └── [feature]/           # Feature-specific components
│   │
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.tsx
│   │   │   ├── RegisterScreen.tsx
│   │   │   └── ForgotPasswordScreen.tsx
│   │   ├── home/
│   │   │   └── HomeScreen.tsx
│   │   └── [feature]/
│   │       └── [Feature]Screen.tsx
│   │
│   ├── navigation/
│   │   ├── RootNavigator.tsx    # Auth check → AuthStack or MainStack
│   │   ├── AuthNavigator.tsx    # Login, Register, ForgotPassword
│   │   ├── MainNavigator.tsx    # Tab or Drawer navigator
│   │   └── types.ts             # Navigation param types
│   │
│   ├── services/
│   │   ├── api.ts               # Axios instance or Supabase client
│   │   ├── auth.ts              # Auth service functions
│   │   └── [feature].ts         # Feature-specific API calls
│   │
│   ├── stores/
│   │   ├── useAuthStore.ts      # Zustand auth store
│   │   └── use[Feature]Store.ts # Feature stores
│   │
│   ├── hooks/
│   │   ├── useAuth.ts           # Auth hook
│   │   └── use[Feature].ts      # Custom hooks
│   │
│   ├── utils/
│   │   ├── constants.ts         # App-wide constants
│   │   ├── helpers.ts           # Pure utility functions
│   │   ├── storage.ts           # AsyncStorage wrapper
│   │   └── validation.ts        # Zod schemas or validation functions
│   │
│   ├── types/
│   │   ├── index.ts             # Re-exports
│   │   ├── user.ts              # User interfaces
│   │   └── [entity].ts          # Entity interfaces
│   │
│   ├── theme/
│   │   ├── colors.ts            # Color palette
│   │   ├── typography.ts        # Font sizes, weights, families
│   │   ├── spacing.ts           # Spacing scale (4, 8, 12, 16, 20, 24, 32, 40, 48)
│   │   └── index.ts             # Combined theme export
│   │
│   └── assets/
│       ├── images/              # PNG/JPG images
│       ├── icons/               # SVG icons (if using SVGR)
│       └── fonts/               # Custom font files
│
├── android/                     # Native Android project
├── ios/                         # Native iOS project
├── __tests__/                   # Jest tests
├── .env                         # Environment variables (git-ignored)
├── .env.example                 # Template for .env
├── .gitignore
├── tsconfig.json
├── babel.config.js
├── metro.config.js
├── app.json
├── package.json
└── README.md
```

---

## TypeScript Configuration

### tsconfig.json (with path aliases)
```json
{
  "extends": "@react-native/typescript-config/tsconfig.json",
  "compilerOptions": {
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@screens/*": ["src/screens/*"],
      "@services/*": ["src/services/*"],
      "@stores/*": ["src/stores/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"],
      "@types/*": ["src/types/*"],
      "@theme/*": ["src/theme/*"],
      "@assets/*": ["src/assets/*"],
      "@navigation/*": ["src/navigation/*"]
    }
  }
}
```

### babel.config.js (path alias support)
```javascript
module.exports = {
  presets: ['module:@react-native/babel-preset'],
  plugins: [
    [
      'module-resolver',
      {
        root: ['.'],
        extensions: ['.ios.js', '.android.js', '.js', '.ts', '.tsx', '.json'],
        alias: {
          '@': './src',
          '@components': './src/components',
          '@screens': './src/screens',
          '@services': './src/services',
          '@stores': './src/stores',
          '@hooks': './src/hooks',
          '@utils': './src/utils',
          '@types': './src/types',
          '@theme': './src/theme',
          '@assets': './src/assets',
          '@navigation': './src/navigation',
        },
      },
    ],
  ],
};
```

Install babel plugin: `npm install --save-dev babel-plugin-module-resolver`

---

## Essential Package List

### Navigation
```bash
npm install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs
npm install react-native-screens react-native-safe-area-context
```

### State Management
```bash
npm install zustand
```

### Forms & Validation
```bash
npm install react-hook-form zod @hookform/resolvers
```

### Storage
```bash
npm install @react-native-async-storage/async-storage
```

### Environment Variables
```bash
npm install react-native-config
```

### Icons
```bash
npm install react-native-vector-icons
npm install --save-dev @types/react-native-vector-icons
```

### Splash Screen & App Icon
```bash
npm install react-native-bootsplash
# For app icon generation, use Android Studio / Xcode asset catalogs
```

### Optional: Supabase
```bash
npm install @supabase/supabase-js react-native-url-polyfill
```

### Optional: Image Handling
```bash
npm install react-native-image-picker
```

### Optional: Animations
```bash
npm install react-native-reanimated
```

After installing native dependencies:
```bash
# iOS (macOS only)
cd ios && pod install && cd ..

# Android: rebuild
npx react-native run-android
```

---

## Common Patterns

### Theme Setup (src/theme/colors.ts)
```typescript
export const colors = {
  primary: '#4F46E5',      // Replace with user's choice
  secondary: '#10B981',
  background: '#FFFFFF',
  surface: '#F9FAFB',
  text: '#111827',
  textSecondary: '#6B7280',
  border: '#E5E7EB',
  error: '#EF4444',
  success: '#22C55E',
  warning: '#F59E0B',
} as const;
```

### Navigation Setup (src/navigation/RootNavigator.tsx)
```typescript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { useAuthStore } from '@stores/useAuthStore';
import AuthNavigator from './AuthNavigator';
import MainNavigator from './MainNavigator';

export default function RootNavigator() {
  const isAuthenticated = useAuthStore(state => state.isAuthenticated);

  return (
    <NavigationContainer>
      {isAuthenticated ? <MainNavigator /> : <AuthNavigator />}
    </NavigationContainer>
  );
}
```

### Zustand Auth Store (src/stores/useAuthStore.ts)
```typescript
import { create } from 'zustand';

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  setUser: (user: User | null) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,
  isLoading: true,
  setUser: (user) => set({ user, isAuthenticated: !!user }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```

---

## Platform-Specific Notes

### Android
- `android/app/build.gradle` — set `applicationId`, `versionCode`, `versionName`
- `android/app/src/main/res/` — app icons go in mipmap-* folders
- Signing: generate keystore for release builds

### iOS
- `ios/[AppName]/Info.plist` — bundle ID, permissions
- `ios/[AppName]/Images.xcassets/AppIcon.appiconset/` — app icons
- Signing: Apple Developer account required for device builds

---

## Environment Variables

### .env
```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
API_BASE_URL=https://api.example.com
```

### .env.example (committed to git)
```
SUPABASE_URL=
SUPABASE_ANON_KEY=
API_BASE_URL=
```

### Access in code (with react-native-config)
```typescript
import Config from 'react-native-config';

const supabaseUrl = Config.SUPABASE_URL;
```

---

## Debugging Tips

- **Metro bundler**: `npx react-native start --reset-cache`
- **Android rebuild**: `cd android && ./gradlew clean && cd .. && npx react-native run-android`
- **iOS rebuild**: `cd ios && pod install && cd .. && npx react-native run-ios`
- **Flipper**: Built-in debugger for RN (network, layout, logs)
- **React DevTools**: `npx react-devtools`
