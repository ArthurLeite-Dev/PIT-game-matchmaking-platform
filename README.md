# 🎮 Co-Up: Play Better, Play Together
Project presented at Minas Summit

> An online platform designed for gamers, providing a digital environment where users can connect, interact, and build communities. The site serves as a virtual meeting place, allowing players with different backgrounds and from different regions to meet, chat, share experiences, and build social relationships around shared interests in video games.

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Technologies](#-technologies)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the Project](#-running-the-project)
- [Project Structure](#-project-structure)
- [Implemented Features](#-implemented-features)
- [API and Routes](#-api-and-routes)
- [Contributing](#-contributing)

---

## 🎯 About the Project

**Co-Up** is a complete web platform that promotes social engagement, information sharing, and networking among gamers. The platform goes beyond casual interaction: it strengthens the community and encourages collaboration and entertainment in the world of gaming.

### Key Features

- ✅ Email and password authentication
- ✅ Customizable player profiles with favorite games, genres, and playstyles
- ✅ LFG (Looking for Group) calls to find players
- ✅ Near real-time online presence
- ✅ Automatic suggestions for compatible players
- ✅ Friendships and friend requests
- ✅ User blocking and reporting
- ✅ Modern, responsive interface
- 🚧 Google login (planned, **not implemented**)
- 🚧 Notification system (planned, **not implemented**)

---

## 🛠️ Technologies

### Backend

- **Node.js** + **TypeScript** (ES2022)
- **Express.js** 5.1.0 (web framework)
- **Firebase Admin SDK** (Firestore database)
- **Nodemailer** (email delivery for reports)

### Frontend

- **EJS** + **ejs-mate** (templating engine)
- **CSS3** (custom styling)
- **JavaScript** (Vanilla)

### Development Tools

- **ESLint** + **Prettier** (code quality)
- **tsx** (TypeScript execution)
- **Multer** (file uploads)

### Database

- **Firebase Firestore** (NoSQL database)

---

## 📦 Prerequisites

- **Node.js** >= 18.x
- **npm** >= 9.x (or yarn/pnpm)
- A configured **Firebase** project
- **Firebase Admin SDK** credentials (service account file)

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/ArthurLeite-Dev/PIT-game-matchmaking-platform.git
cd PIT-game-matchmaking-platform
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root with the following variables:

```env
# Firebase
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_WEB_API_KEY=your-web-api-key

# Server
PORT=3000
NODE_ENV=development

# Email (optional - for reports)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

**Note:** To obtain Firebase credentials:
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Select your project.
3. Go to **Project settings** → **Service accounts**.
4. Click **Generate new private key**.

---

## ⚙️ Configuration

### Firebase Setup

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Firestore Database**.
3. Configure security rules (basic example for development):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

4. Enable **Authentication** with the following provider:
   - Email/Password
   - (Google can be configured later, but Google login has not yet been implemented in the application.)

### Firestore Collections

The project uses the following collections:

- `players` – Player profiles
- `calls` – LFG calls
- `friendships` – Friendships and requests
- `presence` – Online presence
- `blocks` – Blocks and reports
- Notification collections may exist as a structure, but there is no functional flow for RF19.

---

## 🎮 Running the Project

### Development Mode

```bash
npm run dev
```

The server will start at `http://localhost:3000`.

### Production Mode

```bash
# Compile TypeScript
npm run build

# Run the build
npm run start
```

### Available Scripts

```bash
npm run dev          # Start in development mode (hot reload)
npm run build        # Compile TypeScript to JavaScript
npm run start        # Run the production build
npm run lint         # Run ESLint
npm run lint:fix     # Automatically fix ESLint issues
npm run format       # Format code with Prettier
npm run format:check # Check formatting without modifying files
```

---

## 📁 Project Structure

```
PIT-game-matchmaking-platform/
├── src/
│   ├── config/           # Configuration (Firebase, env)
│   ├── controllers/      # Controllers (MVC)
│   ├── interfaces/       # Interfaces and contracts
│   ├── models/           # Data models
│   ├── repositories/     # Data access layer
│   │   └── firebase/     # Firebase implementations
│   ├── services/         # Business logic
│   ├── views/            # EJS templates
│   │   ├── auth/         # Authentication pages
│   │   ├── block/        # Block/report pages
│   │   ├── calls/        # LFG call pages
│   │   ├── friends/      # Friends pages
│   │   └── presence/     # Presence widgets
│   ├── web/              # Web middleware and utilities
│   └── types/            # TypeScript type definitions
├── public/               # Static files
│   ├── images/           # Images
│   ├── css/              # CSS stylesheets
│   └── js/               # JavaScript files
├── dist/                 # Compiled build output (generated)
├── .trash/               # Removed files (backup)
├── docs/                 # Documentation
├── index.ts              # Entry point
├── package.json          # Dependencies and scripts
├── tsconfig.json         # TypeScript configuration
├── eslint.config.js      # ESLint configuration
└── .prettierrc           # Prettier configuration
```

---

## ✨ Implemented Features

**Status by requirement (RF):**
✔️ Implemented · ⚠️ Partially implemented · ❌ Not implemented

### 🧱 Core Block: Authentication and Profile

- ✔️ **RF01** — Create an account
  - Complete sign-up system with validation
  - Onboarding integration after registration

- ✔️ **RF09** — Log in with email and password
  - Authentication via Firebase Auth
  - Cookie-based sessions

- ✔️ **RF10** — Password recovery
  - Password reset email sent via Firebase
  - Endpoint: `POST /reset-password`

- ✔️ **RF02** — Set up a profile with a name, photo, and favorite games
  - Complete first-time onboarding
  - Avatar upload
  - Selection of games, platforms, languages, genres, and playstyles

- ✔️ **RF17** — Edit a profile
  - Complete profile editing
  - Update all information
  - Endpoints: `GET /profile/edit`, `POST /profile/edit`

- ❌ **RF11** — Google login (additional feature)
  - Planned for the future
  - `POST /google` endpoint is not yet implemented

---

### 🔍 Search and Matchmaking Block

- ✔️ **RF05** — LFG calls (publish invitations)
  - Create LFG (Looking for Group) calls
  - Filters by game, platform, type (friendly/competitive), and playstyles
  - View and manage calls
  - Join calls
  - Endpoints:
    - `GET /calls`
    - `POST /calls`
    - `POST /calls/:id/join`

- ⚠️ **RF03** — Search for players by game and platform
  - **Partially implemented**
  - Search through the list of calls and online presence
  - Calls can be filtered by `gameId` and `platform`

- ⚠️ **RF07** — Search filters (level, objective, language, region, etc.)
  - **Partially implemented** through call filters:
    - `gameId`
    - `callFriendly` (friendly/competitive)
    - `playstyles`
    - `search`
  - Advanced profile filters (level, region, etc.) have not been implemented yet

- ✔️ **RF16** — Automatic suggestions for compatible players
  - Similar-player matching based on:
    - Shared favorite games
    - Shared favorite genres
    - Shared platforms
  - Endpoint: `GET /players/online/similar`
  - Widget on the home page showing compatible players

---

### 👥 Interaction and Connection Block

- ✔️ **RF06** — View other users' profiles
  - Full profile page
  - Display of public information
  - Actions: add friend, report/block
  - Endpoint: `GET /profile/:uid`

- ✔️ **RF04** — Add a player to favorites
  - Complete friendship system
  - Send and receive friend requests
  - Accept/reject requests
  - Friends list
  - Endpoints:
    - `POST /friends/add`
    - `POST /friends/:uid/accept`
    - `POST /friends/:uid/reject`

- ❌ **RF19** — Notifications for accepted calls
  - **Not implemented**
  - There is no functional notification flow for call events

- ❌ **RF08** — Basic chat between users
  - **Not implemented**

---

### 🛡️ Safety and Moderation Block

- ✔️ **RF13** — Block players
  - Complete user blocking
  - Blocked users do not appear in lists
  - Blocked users' profiles cannot be viewed
  - Endpoint: `POST /block/:uid`

- ✔️ **RF14** — Report inappropriate behavior
  - Complete reporting page
  - Instructions for sending a report email manually
  - Automatic blocking after a report
  - Endpoints:
    - `GET /block/report/:uid`
    - `POST /block/report`

- ❌ **RF20** — Post-match rating (score + comment)
  - **Not implemented**

- ❌ **RF18** — Chat restricted to verified players
  - **Not implemented**

---

### 🧹 Account Management Block

- ❌ **RF12** — Permanently delete an account and its data
  - **Not implemented**
  - Requires a flow using Firebase Admin SDK (not yet developed)

- ❌ **RF15** — Played-match history
  - **Not implemented**
  - The `Call` data structure exists, but there is no history view

---

## 🔌 API and Routes

*Some routes may be planned but not implemented (especially Google login and notifications).*

### Authentication
```
POST   /signup              # Create an account
POST   /login               # Log in with email/password
POST   /reset-password      # Request a password reset
# POST /google              # (planned) Google login - not yet implemented
GET    /login               # Login page
GET    /signup              # Sign-up page
```

### Profile
```
GET    /profile/:uid         # View another player's profile
GET    /profile/edit         # Edit your own profile
POST   /profile/edit         # Update a profile
POST   /onboarding           # Complete onboarding
```

### Calls (LFG)
```
GET    /calls                # List open calls
POST   /calls                # Create a call
GET    /calls/:id             # Call details
POST   /calls/:id/join       # Join a call
POST   /calls/:id/close      # Close a call
POST   /calls/:id/leave      # Leave a call
```

### Friends
```
GET    /friends              # List friends and requests
POST   /friends/add          # Send a friend request
POST   /friends/:uid/accept  # Accept a friend request
POST   /friends/:uid/reject  # Reject a friend request
POST   /friends/:uid/remove  # Remove a friend
```

### Presence
```
POST   /presence/online           # Mark as online
POST   /presence/offline          # Mark as offline
POST   /presence/ping             # Presence heartbeat
GET    /players/online            # List online players
GET    /players/online/similar    # Similar players
```

### Notifications (planned, not implemented)
```
# GET    /notifications            # (planned) List notifications
# POST   /notifications/:id/read   # (planned) Mark a notification as read
# DELETE /notifications/:id        # (planned) Delete a notification
```

### Blocking/Reporting
```
GET    /block/report/:uid    # Reporting page
POST   /block/report         # Submit a report
POST   /block/:uid           # Block a user
POST   /block/unblock/:uid   # Unblock a user
```

### Other
```
GET    /home                 # Home page
GET    /terms                # Terms of service
GET    /health               # Health check
GET    /                     # Redirect to /home or /login
```

---

## 🎨 Interface

The interface was designed with a focus on:

- **Modern design**: UI/UX inspired by gaming applications
- **Responsiveness**: Fully responsive on mobile, tablet, and desktop
- **Dark theme**: Dark-themed design focused on visual comfort for gamers
- **Accessibility**: Semantic structure and appropriate contrast

---

## 📝 Overall Feature Checklist

*Final consolidation of requirements (RFs)*

- ✔️ User registration
- ✔️ User login (email/password)
- ✔️ User profile with favorite games (onboarding + editing)
- ⚠️ Player search with filters (partial — through calls/presence)
- ✔️ LFG call system
- ✔️ View other players' profiles
- ✔️ Add favorites (friendships)
- ❌ In-app chat between players
- ✔️ Password reset
- ❌ Google login
- ❌ Account and data deletion
- ✔️ User blocking
- ✔️ Behavior reporting
- ❌ Match history
- ✔️ Automatic suggestions for compatible players

---

## 🚧 Pending Features

### High Priority
- ❌ Chat between users (RF08)
- ❌ Played-match history (RF15)
- ❌ Post-match rating (RF20)

### Medium Priority
- ❌ Advanced player search outside of calls (full RF03/RF07)
- ❌ User verification (for restricted chat — RF18)
- ❌ Functional notification system (RF19)

### Low Priority
- ❌ Google login (RF11)
- ❌ Push notifications
- ❌ Discord integration
- ❌ Group/clan system
- ❌ Badge and achievement system

---

## 🤝 Contributing

1. Fork the project.
2. Create a branch for your feature (`git checkout -b feature/FeatureName`).
3. Commit your changes (`git commit -m 'Add feature X'`).
4. Push to the branch (`git push origin feature/FeatureName`).
5. Open a pull request.

---

## 📄 License

This project was developed as an academic project for class 3A2, 2025, at COTEMIG.

---

## 📧 Contact

For questions or suggestions about the project, contact the support email:

**suporte.coup@gmail.com**

---

**Developed with ❤️ by the Co-Up team**
