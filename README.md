# A/B/C + X Tracker

A phone app for the A/B/C + X barbell program. It installs from Chrome, works offline in the gym, and keeps your log on your phone.

## Two program modes

Switch in **Settings** or **Program**. Your top sets, accessory weights, history and deload count carry over both ways.

- **ABC + X**: full body, three workouts in rotation.
- **ABCD + X**: an upper/lower split for about four days a week. A is squat, B is bench, C is deadlift and D is overhead press. Opposing muscles are trained back to back, and you can choose to superset the smaller exercises with the switch above them.

## Put it online (one time, about 5 minutes)

1. Sign in at github.com (a free account is fine).
2. Click **+** (top right) → **New repository**. Name it `abcx`, set it to **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Unzip `abcx-app.zip` on your computer. Drag **everything inside** the `abcx-app` folder (index.html, sw.js, manifest.webmanifest, and the `fonts` and `icons` folders) onto the upload box. Click **Commit changes**.
5. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
6. Wait a minute or two. Your app is then at `https://YOUR-USERNAME.github.io/abcx/`.

## Install it on your phone

Open that link in **Chrome** on your Android phone. Then tap **⋮ → Install app** (or **Add to Home screen**). It gets its own icon, opens full screen, and works with no signal.

**iPhone:** open the link in **Safari**, tap the **Share** button, then **Add to Home Screen**. Use it from the Home Screen icon, not a Safari tab, so iOS keeps your data. The rest timer beeps but can't vibrate on iPhone, and the beep is silent when the ring switch is set to silent.

## Your data

Everything you log is stored on the phone only. Use **Settings → Back up** now and then. That saves a small file that can restore your log on a new phone. On iPhone, pick **Save to Files** in the share sheet.

## Updating the app later

Upload the changed files to the same repo, replacing the old ones. In `sw.js`, change `VERSION` (for example `abcx-v1` → `abcx-v2`) so phones pick up the new version. Your logged data is not touched.
