# My Finances PWA

An offline-first personal finance tracker that can be installed to iPhone Home Screen.

## Deploy (no Mac)
1. Create a GitHub account if needed.
2. Create a new public repository (e.g. `my-finances-pwa`).
3. Upload all files from this folder to the repository root.
4. Repository Settings → Pages → Deploy from a branch → `main` / root → Save.
5. Wait for the Pages URL (usually `https://YOURNAME.github.io/my-finances-pwa/`).
6. Open that URL in Safari on your iPhone.
7. Share button → Add to Home Screen → Add.

## Notes
- Data is saved in browser localStorage on the device.
- Use Settings → Backup data regularly to export JSON.
- Use Settings → Restore backup to import your backup.
- Export CSV from Activity.
- Opening balance is separate and never treated as income.
- Use HTTPS hosting for PWA installation/offline service worker.
