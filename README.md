# Dryad

A lightweight, responsive botanical to-do web app. The main app is contained in `index.html`.

## Deploy on GitHub Pages

1. Upload the files in this folder to the root of the `main` branch.
2. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, then Save.
3. Open the published HTTPS URL. If supported, install using your browser’s install or Add to Home Screen option. Like Chronos and Hermes, Dryad uses a single HTML application, manifest and icons without a service worker. A fresh offline launch is not guaranteed; local task storage and pending sync remain available when the app is loaded.

## Firebase (existing backend)

Dryad uses the same Firebase configuration, Google sign-in and `dashboards/{uid}` document as Chronos and Hermes. No new collection, rule, or document fields are needed. Dryad uses namespaced entries within the existing `todos` array; the native hidden flag keeps them out of Chronos's active/completed lists, but they remain visible in Chronos's Hidden view. Dryad stores its own hidden state in a short notes prefix. Notes are limited to 4995 characters, and the existing 400-task limit is shared with Chronos.

Transactions preserve unrelated dashboard records. Chronos currently saves its entire cached document, so avoid simultaneous editing and reload Chronos after Dryad changes to reduce the risk of stale overwrites. No changes to Chronos or Hermes are included. Pending local Dryad operations and locally cached tasks are retained across the frontend migration. Any tasks previously synced only to the old collection on another device are not retrieved automatically.

Use the existing authorised Google account. If Firebase denies access, export a backup and check account access; do not loosen existing security rules. Guest tasks and archives are device-local. Live synchronization must be verified on the hosted site.
