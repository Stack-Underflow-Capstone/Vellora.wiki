**Login / Register Page UI**

Owner: Ronald Perez

**Overview**

Our login and register screens are how users get into the app. On login they enter email and password, or they can use Google. After the backend returns tokens we save the access token and send them to the main tabs screen (or somewhere else if there is a redirect link). Register asks for first name, last name, email, and password, does basic validation on the front end, then creates the account through our API. We used React Native components and split the styling into LoginStyles and RegisterStyles. KeyboardAvoidingView is there so the keyboard does not cover inputs on iOS.

**Requirements Covered**

Replace the bullets below with your real requirement IDs from the SRS if your instructor wants them numbered.
Users can log in with email and password. Users can register with name, email, and password (password at least 8 characters). Users can start Google sign-in from the login screen. After login or register succeeds, the user gets routed into the app with a token stored for later API calls.

**Design / Architecture**

Login is wired through Expo Router. login.tsx renders LoginPage from pages/LoginPage.tsx. Register lives in pages/Register.tsx and we navigate to it with /pages/Register. There is a link from the login footer to register. For Google we request an authorize URL from the backend and open it with Linking.openURL. When Google sends the user back, oauth/[provider]/callback.tsx reads the parameters, saves the token if everything looks good, and sends them to (tabs) or a redirect if one was passed.
The auth logic is mostly in services/auth.ts: login, register, getting the provider URL, and handling the OAuth callback. API paths come from constants/api.ts so we are not hardcoding full URLs everywhere. Tokens go into tokenStorage after a successful login, registration, or OAuth callback.

**APIs or Services Used**

We call our backend through fetch wrappers in auth.ts. Login posts form data to /auth/login with username and password (username is the email). Register posts JSON to /auth/register with email, password, full name, and we send role as "employee". Google uses GET on /auth/providers/google/authorize with redirect_uri, then the callback route hits /auth/providers/google/callback with code and state when needed.
EXPO_PUBLIC_API_BASE_URL has to point at the right server. On Android, OAuth redirect can use EXPO_PUBLIC_ANDROID_REDIRECT_URI. If that does not match what the backend and Google expect, Google login breaks.

**Endpoints Created or Consumed**

We only consume these from the frontend. We did not build new endpoints in this feature: POST /auth/login, POST /auth/register, GET /auth/providers/google/authorize, GET /auth/providers/google/callback.

**Data Model Changes**

Nothing is stored locally beyond what React keeps in state for the form. The backend returns user info plus tokens. We match that with the AuthResponse types in auth.ts. Registration combines first and last into one full_name string before sending.

**UI / UX**

Login (LoginPage) shows the logo at the top, email field, password field, Login button, Continue with Google, and a Sign up text link to register. Errors show as red text in the message area. Success shows a short message before navigation.
Register (Register.tsx) shows the logo, first name, last name, email with a simple regex check, and password with an 8 character minimum. Submit shows a loading spinner on the button while the request runs.
The OAuth callback screen is mostly loading or error while we finish the redirect flow. Users usually do not stay there long.

**Permissions & Privacy**

Login does not need camera or location by itself. Google sign-in opens the external browser flow through Linking. Passwords are not saved on the device in these files. Only the access token gets stored in memory through tokenStorage, so if the app fully closes you might lose the session depending how the rest of the app handles it.

**Testing**

We do not have automated tests in the repo for these screens right now. We tested manually: wrong password, empty fields, register with bad email, and Google OAuth against our dev backend. With more time we would add tests around the auth service with mocks.

**Issues**

The token only lives in memory in tokenStorage, so persistence across restarts is limited unless something else saves it. OAuth redirect URIs have to match everywhere (Google console, backend, env vars). React Native and web can behave differently, so if we ship web we need to verify this flow there too.