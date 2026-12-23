# F.E.L.I.X. iPhone PWA

## Publish
Upload the contents of this folder to the root of a GitHub repository. Keep `index.html`, `manifest.webmanifest`, and `service-worker.js` at the repository root, and keep the `icons` folder.

In GitHub: repository -> Settings -> Pages -> Build and deployment -> Deploy from a branch -> `main` -> `/(root)` -> Save.

GitHub Pages publishes the app source publicly. Do not put private information, API keys, or personal records in this repository.

## Install on iPhone
After the Pages site is live, open its HTTPS URL in Safari -> Share -> Add to Home Screen -> Add.

## Data and limitations
Schedules and notes are saved in localStorage on the iPhone/browser origin. They are not uploaded by this app. Clearing Safari website data may erase them. Use the same published URL and Safari for consistent access. The service worker caches the app shell for later offline launches after the first successful visit. This initial version does not yet implement native iOS notifications or cloud sync.
