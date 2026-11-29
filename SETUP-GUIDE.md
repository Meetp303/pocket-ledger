# Pocket Ledger — setup guide

You do this once. Total time: about 45 minutes (Gmail and AI parts are optional and can be done later).

---

## Part 1 — Put the app online (GitHub Pages, free) · ~10 min

1. Go to **github.com** → **Sign up**. Pick a username (it becomes part of your app's address).
2. Top-right **+** → **New repository**.
   - Name: `kharcha` · Visibility: **Public** · click **Create repository**.
3. On the new page, click **uploading an existing file**.
   Drag in every file from this folder (`index.html`, `config.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `firestore.rules`, this guide) → **Commit changes**.
4. Repository **Settings** → **Pages** (left menu).
   - Source: **Deploy from a branch** · Branch: **main** · Folder: **/ (root)** → **Save**.
5. Wait 1–2 minutes and refresh. Your address appears at the top:
   `https://YOUR-USERNAME.github.io/kharcha/`
   (It will show "Connect your database" until Part 2 is done.)

## Part 2 — Login and database (Firebase, free) · ~15 min

1. Go to **console.firebase.google.com** → sign in with the Google account you'll use for Pocket Ledger → **Create a project** → name it `kharcha` → you can turn Google Analytics **off** → **Create**.
2. **Turn on Google sign-in**
   - Left menu **Build → Authentication → Get started**.
   - **Sign-in method** tab → **Google** → **Enable** → choose your email as support email → **Save**.
   - **Settings** tab → **Authorized domains** → **Add domain** → type `YOUR-USERNAME.github.io` → **Add**.
3. **Create the database**
   - **Build → Firestore Database → Create database**.
   - Location: **asia-south1 (Mumbai)** → **Start in production mode** → **Create**.
   - Open the **Rules** tab. Delete what's there and paste the contents of `firestore.rules`.
   - Replace `YOUR_EMAIL@gmail.com` with your Gmail address → **Publish**.
     (This is what makes the data private: only that Google account can read or write it.)
4. **Get your app's settings**
   - Gear icon (top-left) → **Project settings** → scroll to **Your apps** → click the **</>** (Web) icon.
   - Nickname `kharcha` → **Register app**. You'll see a block called `firebaseConfig`.
5. **Paste them into the app**
   - On GitHub, open your `kharcha` repository → click **config.js** → pencil icon (Edit).
   - Replace each `PASTE_…` value with the matching value from `firebaseConfig` → **Commit changes**.
6. Wait a minute, open your address, click **Sign in with Google**. Done — the app works.

## Part 3 — Gmail import (optional) · ~10 min

1. Go to **console.cloud.google.com** and pick the **kharcha** project at the top (Firebase created it).
2. **APIs & Services → Library** → search **Gmail API** → **Enable**.
3. **Google Auth Platform** (or **APIs & Services → OAuth consent screen**):
   - **Audience** → **Test users** → **Add users** → your Gmail → Save.
   - **Data access** → **Add or remove scopes** → find `.../auth/gmail.readonly` → tick it → **Update** → **Save**.
   - Leave the app in **Testing**. No verification is needed for your own use.
4. In Pocket Ledger → **Gmail import → Connect Gmail**. Google will say *"Google hasn't verified this app"* — that's expected because it's your own app. Click **Continue**, tick the Gmail permission, and allow.

## Part 4 — AI features (optional) · ~5 min

1. Go to **console.anthropic.com** → sign up → add a payment method / credits (billed separately from any Claude subscription, pay-as-you-go).
2. **API keys → Create key** → copy it (starts with `sk-ant-`).
3. In Pocket Ledger → **Setup → AI assistant** → paste → **Save** → **Test key**.
   The key stays only in that browser — repeat on your phone if you want AI there too. Never share it.

## Part 5 — Put it on your phone

- **Android (Chrome):** open your address → ⋮ menu → **Add to Home screen**.
- **iPhone (Safari):** open your address → Share → **Add to Home Screen**.
- Sign in with the same Google account — your entries appear instantly.

## Repository name

The guide uses `kharcha` as the repository name. You can use `pocket-ledger` instead — your address becomes `https://YOUR-USERNAME.github.io/pocket-ledger/`. Nothing else changes.

## Moving data you already entered

In the old version (Claude or the browser file): **Setup → Download backup**.
In the new app: **Setup → Restore backup** → pick that file.

## Updating the app later

When you get a new `index.html`, open it on GitHub → upload / replace the file → commit.
Your expenses are in Firebase, not in the file, so nothing is lost.
