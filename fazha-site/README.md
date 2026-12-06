# Fazha site

One-page site for art, websites and domains. Black and white, with a glowing dimple dock for navigation.
Files: `index.html` (site and admin) and `firebase-config.js` (your Firebase settings).
Icons: `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `site.webmanifest`. Replace these files to change the site icon.

## How orders and admin work

- The order form saves each order to Firebase Firestore (free Spark plan).
- Open `/#admin` and sign in with your admin email and password to see orders, set their status or delete them.
- Admin also edits items and prices. They are saved to Firestore and show on the site straight away.
- The password is never stored in this repo. It lives in Firebase Authentication.

## Set up Firebase (about 5 minutes)

1. console.firebase.google.com, Add project (Analytics can be off).
2. Build, Authentication, Get started, Sign-in method: turn on Email/Password.
3. Users, Add user: your admin email and a strong password.
4. Build, Firestore Database, Create database (production mode). Open Rules, paste the rules below, replace `ADMIN_EMAIL`, Publish.
5. Project settings, Your apps, add a Web app, then copy its config values into `firebase-config.js`.
6. Authentication, Settings, Authorized domains: add `USERNAME.github.io` (and `fazha.site` if you connect it).

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function admin() { return request.auth != null && request.auth.token.email == 'ADMIN_EMAIL'; }
    match /site/{d} { allow read: if true; allow write: if admin(); }
    match /orders/{o} {
      allow read, update, delete: if admin();
      allow create: if request.resource.data.keys().hasOnly(['item','name','contact','idea','currency','price','status','createdAt'])
        && request.resource.data.status == 'new'
        && request.resource.data.name.size() < 120
        && request.resource.data.contact.size() < 120
        && request.resource.data.idea.size() < 3000;
    }
  }
}
```

## Put it on GitHub

1. Create an empty repository on github.com, for example `fazha-site`.
2. In this folder run:

```bash
git init && git add . && git commit -m "Fazha site"
git branch -M main
git remote add origin https://github.com/USERNAME/fazha-site.git
git push -u origin main
```

3. Repository, Settings, Pages, Deploy from a branch, `main` and `/ (root)`.
   The site appears at `https://USERNAME.github.io/fazha-site/`. Use Pages, Custom domain to connect fazha.site.
