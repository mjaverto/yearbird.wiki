# OAuth Setup (Self-Hosting)

If you are running Yearbird yourself, you need your own Google OAuth client.

## 1) Create a Google Cloud project
1. Open https://console.cloud.google.com/
2. New Project -> name it "Yearbird" (or any name you like).

## 2) Enable Google Calendar API
1. APIs & Services -> Library
2. Search for "Google Calendar API" and Enable.

## 3) Configure OAuth consent screen
1. APIs & Services -> OAuth consent screen
2. Choose External (unless you have a Google Workspace org).
3. Fill required fields (app name, support email).
4. Add scope: https://www.googleapis.com/auth/calendar.readonly
5. Add your email as a Test user.

## 4) Create OAuth client ID
1. APIs & Services -> Credentials -> Create Credentials -> OAuth client ID
2. Application type: Web application
3. Authorized JavaScript origins:
   - http://localhost:5173 (local dev)
   - https://your-domain.com (production)
4. Copy the Client ID (ends with .apps.googleusercontent.com).

## 5) Configure Yearbird
Create .env.local in the repo root:

VITE_GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com

Do not commit .env.local.

## 6) Test
1. npm run dev
2. Sign in with Google
3. Confirm events load

## Common errors
- "This app is not verified": Use Advanced -> Continue. Verify later for production.
- "Invalid client": Client ID typo or wrong origin.
- CORS: Ensure the exact origin is listed in OAuth settings.
