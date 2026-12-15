IRCTC Booking Companion — PWA package

FILES
- index.html: app
- manifest.webmanifest: install identity and display settings
- service-worker.js: offline app shell
- icons/: Android app icons

PUBLISHING
1. Extract this ZIP on your phone.
2. Create a new PUBLIC repository on GitHub, e.g. irctc-booking-companion.
3. Upload the CONTENTS of this folder (not the outer folder) to the repository root.
4. In GitHub repository Settings > Pages:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Save
5. Wait for GitHub Pages to publish. Open the HTTPS address shown in Settings > Pages using Chrome on Android.
6. In Chrome, use the three-dot menu > Install app or Add to Home screen.
7. Launch the installed app once while online. The app shell is then cached for offline opening.

NOTES
- The Google Calendar reminder action requires internet and Google Calendar.
- The countdown works offline after the app has been loaded and cached, but its clock is only as accurate as the phone clock.
- This app does not send background alarms itself, check live seats, log into IRCTC, or book tickets.
- The IRCTC button may still require you to open RailOne manually if Android does not hand off the link to the app.
