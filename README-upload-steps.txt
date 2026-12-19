COACHES CORNER — SEPARATE APP UPLOAD STEPS
==========================================
This is a SEPARATE installable app, not a Lady Gyrene hub module.
Do NOT upload these files into the ladygyrene repo.

1. On github.com, create a new PUBLIC repository named: coaches-corner
   (no README, no .gitignore, no license — empty repo).
2. Upload ALL files in this package to the ROOT of coaches-corner:
   index.html, manifest.webmanifest, sw.js,
   apple-touch-icon.png, icon-192.png, icon-512.png, maskable-512.png
3. Repo Settings -> Pages -> Source: GitHub Actions.
   If asked to configure a workflow, choose the static HTML / Pages workflow
   and commit it. (Same setup as the ladygyrene repo.)
4. Wait for the green check deploy.
5. App address: https://jelaniakil21.github.io/coaches-corner/
6. On the phone: open that address, Install app (Android) or
   Add to Home Screen (iPhone). Icon name: Coaches Corner.
7. Sign in with a coach passcode. Player passcodes are turned away.

The Lady Gyrene hub (Check-In | Film Study | Scorecard) is untouched.
Coaches Corner links out to those three pages; they open in the hub app/browser.
