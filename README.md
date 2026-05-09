# Quizify

Quizify is a Firebase-backed Next.js quiz app with email/password auth, Google sign-in, creator quiz publishing, quiz attempts, dashboard analytics, leaderboard writes, and Storage-backed quiz thumbnails.

## Firebase Setup

1. Create a Firebase project.
2. Enable Authentication providers:
   - Email/Password
   - Google
3. Enable Firestore Database in production mode.
4. Enable Firebase Storage.
5. Add a Web app in Firebase project settings and copy the web config into `.env.local`.

```env
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=...
```

Deploy rules and indexes:

```bash
firebase login
firebase use <project-id>
firebase deploy --only firestore:rules,firestore:indexes,storage
```

Admin users should be assigned with Firebase Admin SDK custom claims, not from the frontend:

```js
await admin.auth().setCustomUserClaims(uid, { role: 'admin' });
```

## Local Development

```bash
npm install
npm.cmd run dev
```

Open `http://localhost:3000`.

## Verification

```bash
npm.cmd run lint
npm.cmd run build
```

## Deployment to Vercel

1. Push the project to GitHub.
2. Import the repo into Vercel.
3. Add every `NEXT_PUBLIC_FIREBASE_*` value in Vercel Project Settings.
4. Deploy.
5. Add the Vercel domain to Firebase Authentication authorized domains.

## Missing Dependencies

No new runtime dependencies are required beyond the current `firebase`, `next`, `react`, and `react-dom` packages.

## Architecture

- `src/lib/firebase.ts`: Firebase initialization and env validation.
- `src/lib/firestore.ts`: Firestore/Storage service layer and data mappers.
- `src/lib/firebase-errors.ts`: User-friendly Firebase error handling.
- `src/contexts/AuthContext.tsx`: persistent auth, Google sign-in, role-backed user profile.
- `src/app/create-quiz`: creator quiz publishing with optional thumbnail upload.
- `src/app/quizzes`: public quiz discovery.
- `src/app/quiz/[id]`: quiz taking, attempt saving, quiz stats, leaderboard writes.
- `src/app/dashboard`: real user stats, history, and creator quiz data.
- `firestore.rules`, `storage.rules`: production Firebase security baseline.
