# Mirror Minute: setup (about 15 minutes)

## 1. Test it right away (no setup)
Upload `index.html` to GitHub Pages (step 3). Without a Firebase config it runs in "This phone only" mode, so you can check the camera right away.

## 2. Firebase (shared feed)
1. Go to https://console.firebase.google.com, click **Add project**, name it, and skip Analytics.
2. **Build → Firestore Database → Create database**. Pick a US location and start in **production mode**.
3. Open the **Rules** tab, paste this, and click **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{id} {
      allow read: if true;
      allow create, update: if request.resource.data.keys().hasOnly(['userId','name','day','at','elapsed','img'])
        && request.resource.data.img is string
        && request.resource.data.img.size() < 900000
        && request.resource.data.name is string
        && request.resource.data.name.size() <= 20;
      allow delete: if false;
    }
    match /crowns/{id} {
      allow read: if true;
      allow create, update: if request.resource.data.keys().hasOnly(['userId','day','postId']);
      allow delete: if true;
    }
  }
}
```

4. Go to **Project settings (gear) → General → Your apps → Web (`</>`)**, register an app, and copy the `firebaseConfig` values.
5. Paste `apiKey`, `authDomain`, `projectId` and `appId` into `FIREBASE_CONFIG` at the top of the script in `index.html`.

The Firebase web API key is meant to be public. The rules above are what protect your data.

## 3. Host it on GitHub Pages
1. Create a new **public** repository on github.com, for example `mirror-minute`.
2. Click **Add file → Upload files**, upload `index.html`, and commit.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/mirror-minute/`.

## 4. On your phone
- Open the link in **Safari** (iPhone) or **Chrome** (Android) and allow camera access.
- iPhone: tap **Share → Add to Home Screen** so it opens full screen like an app.
- Anyone with the link can see and post. Only share it with people you want in.
