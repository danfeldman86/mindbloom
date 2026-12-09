# Turning on Google Drive sync for MindBloom

MindBloom can back up entries to each user's own Google Drive, in a hidden app folder
(scope `drive.appdata`). There is no server: the app talks to Google directly from the browser.
Until you paste a client ID into `index.html`, the Drive option stays hidden and the app works as before.

The steps below use the app's address on Vercel: `https://mindbloom-journal.vercel.app/`.
Sign-in only works on the addresses you register in step 1.6, so Vercel preview deployments
(the long `…-git-…vercel.app` URLs) won't be able to connect to Drive unless you add them too.

## 1. Create the Google Cloud project (one time, ~10 min)

1. Go to https://console.cloud.google.com and create a project, e.g. **MindBloom**.
2. **APIs & Services → Library** → search **Google Drive API** → **Enable**.
3. **Google Auth Platform** (OAuth consent screen) → **Get started**:
   - App name: `MindBloom`, user support email: your Gmail.
   - Audience: **External**.
   - Contact email: your Gmail. Finish.
4. **Data Access** → **Add or remove scopes** → add
   `https://www.googleapis.com/auth/drive.appdata` → Save.
5. **Audience** → leave status on **Testing** → **Add users** → add your own Gmail
   (and anyone else who should be able to sign in, up to 100).
6. **Clients** → **Create client** → type **Web application**:
   - Authorized JavaScript origins: `https://mindbloom-journal.vercel.app`
   - Authorized redirect URIs: `https://mindbloom-journal.vercel.app/`
     (exactly this, with the trailing slash)
   - For testing on your Mac, you can also add `http://localhost:8000` and `http://localhost:8000/`.
   - Create, then copy the **Client ID** (ends in `.apps.googleusercontent.com`).

## 2. Put the client ID in the app

In `index.html`, find:

```js
const GOOGLE_CLIENT_ID = "";
```

paste the client ID between the quotes, then commit and push. Vercel redeploys automatically.

## 3. Use it

Open MindBloom → **⋯** → **Back up to Google Drive** → choose your Google account → allow access.
Do this on each device; entries from all devices are merged.

- Syncs automatically about 1.5 s after each change and whenever the app is opened.
- Google only grants access for about an hour at a time. After that, a **Reconnect** banner
  appears; one tap usually reconnects without asking anything. Entries are always saved
  on the device first, so nothing is lost while disconnected.
- **⋯ → Disconnect Google Drive** stops syncing and optionally clears the entries from that device
  (they stay in Drive).
- The PIN stays per device and is not synced.

## 4. Opening it up to anyone (optional)

While in **Testing**, only the test users you added can sign in. To let anyone use it:

1. Under **Branding**, fill in:
   - App home page: `https://mindbloom-journal.vercel.app/`
   - Privacy policy: `https://mindbloom-journal.vercel.app/privacy.html`
   - Authorized domain: `mindbloom-journal.vercel.app`
2. **Audience → Publish app**.

`drive.appdata` is listed by Google as a non-sensitive scope, so no sensitive-scope review is needed.
Google may still ask for a brand check if you show a logo on the sign-in screen.
