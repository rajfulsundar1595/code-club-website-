# Code Club

A Next.js application for the Code Club community, events, members, quizzes, and administration.

## Requirements

- Node.js 24.12 or newer (required by the resolved Firebase SDK dependencies)
- npm
- A MongoDB connection string for routes that use MongoDB
- Firebase project configuration for Firebase Authentication and Cloud Firestore

## Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env.local` and fill in the values required by the features you use.
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000).

## Firebase

The client Firebase configuration is in `firebase-applet-config.json` and is used by `lib/firebase/client.ts` for Firebase Authentication and Cloud Firestore. The project responds to Firestore API requests. A direct unauthenticated read currently returns `PERMISSION_DENIED`, so confirm the deployed Firestore rules permit the intended operations and test reads/writes while signed in. Do not loosen Firestore rules just to make an unauthenticated connectivity probe succeed.

Firebase web API keys identify the web app; they are not service-account credentials. Never put service-account private keys in client code. If this app is moved to another Firebase project, replace the app configuration with that project's web-app settings and ensure its Firestore database, Authentication providers, and security rules are configured.

## Environment variables

Set only the variables needed by your enabled features. `MONGODB_URI`, `JWT_SECRET`, and `USER_JWT_SECRET` are needed for the database-backed authentication routes. Configure the admin credentials before using the admin bootstrap endpoint. Cloudinary variables enable image uploads, mail variables enable email, and `NEXT_PUBLIC_SITE_URL` is used for site metadata and sitemap URLs.

## Other commands

```bash
npm run build
npm run start
npm run lint
```
