# TaskFlow

A personal task management mobile app built for the **KnockOnce React Native Developer Intern** take-home assignment


## Tech Stack

| Area | Technology |
|---|---|
| Framework | React Native (Expo SDK 56) + TypeScript |
| Navigation | React Navigation v7 — native stack + bottom tabs |
| State Management | Zustand |
| HTTP Client | Axios + JSONPlaceholder |
| Session Persistence | AsyncStorage |
| Notifications | expo-notifications |
| Offline Support | AsyncStorage task cache |
| Build | EAS Build (APK) |

---

## Project Structure

```
TaskFlow/
├── app/
│   ├── navigation/
│   │   └── AppNavigator.tsx       # Stack + tab navigator, auth gating
│   └── screens/
│       ├── LoginScreen.tsx         # Email/password login with demo fill
│       ├── DashboardScreen.tsx     # Personal task list with category cards
│       ├── AddTaskScreen.tsx       # Add task form with category selector
│       ├── GroupsScreen.tsx        # Group collaboration screen
│       └── ProfileScreen.tsx       # User profile, settings, logout
├── components/
│   ├── Button.tsx                  # Reusable button with variants
│   ├── Input.tsx                   # Reusable input with error state
│   ├── TaskCard.tsx                # Task row with toggle + category pill
│   ├── TaskSkeleton.tsx            # Shimmer loading placeholder
│   └── EmptyState.tsx              # Empty list illustration
├── services/
│   ├── authService.ts              # JWT simulation + AsyncStorage session
│   ├── taskService.ts              # Axios calls to JSONPlaceholder
│   ├── cacheService.ts             # Offline task caching
│   └── notificationService.ts     # expo-notifications wrapper
├── store/
│   └── index.ts                    # useAuthStore, useTaskStore, useGroupStore
├── utils/
│   ├── types.ts                    # TypeScript interfaces
│   ├── theme.ts                    # Light + dark color tokens
│   ├── ThemeContext.tsx             # Dark mode context + provider
│   └── validation.ts               # Email, password, task title validators
├── assets/                         # Icons and images
├── eas.json                        # EAS build configuration
├── app.json                        # Expo config
├── AI_USAGE.md                     # AI tool disclosure
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- Expo Go app on your Android/iOS device, **or** Android Studio with an emulator

### Install & Run

```bash
git clone https://github.com/your-username/TaskFlow.git
cd TaskFlow
npm install
npx expo start
```

Scan the QR code with **Expo Go** or press `a` to open on an Android emulator.

### Web preview

```bash
npx expo install react-dom react-native-web
npx expo start --web
```

---

## Demo Credentials

| Name | Email | Password |
|---|---|---|
| Palak Sharma | `palak@taskflow.app` | `palak123` |
| Demo User | `demo@taskflow.app` | `demo123` |
| Test User | `test@test.com` | `test123` |

---

## Features

### Core (required)

- **Login** — email + password validation, demo credential auto-fill, error alerts
- **Session persistence** — JWT-style token stored in AsyncStorage, restored on app relaunch
- **Task dashboard** — personal task list with live search, All / Pending / Done filters, pull-to-refresh
- **Category cards** — Work, Business, Personal, Health cards that filter the list on tap
- **Add task** — title + category selector (5 options) + optional due date + notes
- **Toggle completion** — circle checkbox, optimistic update, strikethrough on done
- **Profile screen** — user stats, dark mode toggle, notification toggle, working logout

### Bonus features

| Feature | Implementation |
|---|---|
| **Dark Mode** (+3) | Full `ThemeProvider` with light / dark / system modes. Toggle in Profile. Persisted in AsyncStorage. |
| **Offline Task Caching** (+5) | `cacheService.ts` saves tasks to AsyncStorage on every fetch. Loads from cache when offline with a status banner. |
| **Push Notifications** (+5) | `expo-notifications` — fires on task added and task completed. Permission requested on login. Toggle in Profile. |
| **App Store Ready Build** (+5) | EAS Build configured with `eas.json`, `app.json` with proper `package`, `bundleIdentifier`, adaptive icon, and splash screen. |

### Additional features (beyond spec)

- **Groups screen** — create a group (generates a share code), join a group by code, assign tasks to teammates, view tasks assigned to you vs by you
- **Progress bar** — percentage of tasks completed shown on dashboard
- **Category filter cards** — tappable Work / Business / Personal / Health cards
- **Skeleton shimmer** loading states
- **Empty states** with contextual messages

---

## Architecture

### Authentication
On login, a JWT-style token is generated client-side (base64 header + payload + signature) and stored in AsyncStorage alongside the user object. On app launch, `restoreSession()` reads the token, checks the `exp` field, and restores the session silently — no re-login needed until the token expires (24 hours).

### State management
Three Zustand stores:
- `useAuthStore` — user session, login, logout, restore
- `useTaskStore` — personal tasks (pre-seeded + user-created), toggle, delete
- `useGroupStore` — groups, group tasks, assign/toggle group tasks

### Task data
Tasks are pre-seeded locally (15 realistic everyday tasks) rather than fetched from JSONPlaceholder, so the dashboard shows meaningful personal content immediately. JSONPlaceholder is still used for `POST /todos` when a new task is created, demonstrating API integration.

### Offline caching
`cacheService.ts` writes the full task array to AsyncStorage after every successful fetch. If the next fetch fails (no network), it loads from cache and shows an offline indicator. Pending operations (tasks added offline) are queued and can be synced when the connection is restored.

---

## Submission Checklist

- [x] App runs on Android emulator and Expo Go
- [x] Login flow works with session persistence after restart
- [x] Tasks can be added, searched, filtered, and toggled
- [x] Pull-to-refresh on the dashboard
- [x] Profile screen with working logout
- [x] Category-based task organisation
- [x] Groups screen — create, join, assign, view assigned tasks
- [x] Dark mode (full theme support)
- [x] Push notifications (expo-notifications)
- [x] Offline caching (AsyncStorage)
- [x] EAS Build configured (APK)
- [x] TypeScript throughout — 0 type errors
- [x] Folder structure matches assignment spec
- [x] `AI_USAGE.md` included with full disclosure
- [x] Demo video recorded (see submission email)

---

## AI Usage

See [`AI_USAGE.md`](./AI_USAGE.md) for full disclosure of which parts of this project were AI-assisted and which were written manually.
