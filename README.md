# Dryad

A lightweight, responsive botanical to-do PWA. The main app is contained in `index.html`.

## Deploy on GitHub Pages

1. Upload the files in this folder to the root of the `main` branch.
2. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, then Save.
3. Open the published HTTPS URL. Install using your browser’s install or Add to Home Screen option. The service worker caches the app shell after the first successful visit.

## Firebase

Dryad uses the existing Chronos Firebase project, but stores data in `dryadTodos/{uid}`. It does not write to Chronos's `dashboards` collection. In Firebase Authentication, add the actual Pages hostname to Authorized domains if not present (for the standard Pages URL this is `mistervaliant.github.io`). Ensure Google sign-in is enabled.

Add this match **inside the existing Firestore `match /databases/{database}/documents` block**, preserving other rules and any existing access restrictions. Review the complete rules for broader grants and test before publishing.

```
match /dryadTodos/{uid} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

Never add admin credentials or service-account keys to this public repository. Firebase web configuration is client-side configuration; enforce access through Firebase rules.

Guest tasks and older archives are device-local. Signed-in tasks sync after configuration. Live auth, cross-device sync and installability should be verified on the deployed site.
