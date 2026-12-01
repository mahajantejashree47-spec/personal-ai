# Personal AI Assistant — phone-first starter

This is a first working **installable web app (PWA)** designed for an Android phone. It is the most practical first step when development is phone-only; it can be added to the home screen and later wrapped in a native Android app.

## Included
- Home dashboard
- Tasks with completion and deletion
- Quick notes
- Custom pet-care checklist
- Basic text assistant responses (offline rules, not a connected AI model)
- Browser speech recognition where supported
- Spoken read-aloud responses where supported
- Offline app-shell caching after first successful load

## Important limitations
- Data is stored in this browser on this device; clearing browser data can erase it.
- No account, cloud sync, AI API, background scheduling, guaranteed notifications, email, calendar, payments, or automatic phone actions yet.
- Voice recognition support varies by browser and may require internet/microphone permission.
- Do not rely on this starter app as the only reminder for medication, veterinary care, or emergencies.
- Never enter passwords, bank credentials, or sensitive financial information.

## Put it on your Android phone
A PWA needs to be served over HTTPS (or localhost). Easiest phone-only route:
1. Create a private GitHub repository and upload the contents of this folder.
2. Enable GitHub Pages in repository Settings → Pages → deploy from the main branch and root folder.
3. Open the generated HTTPS Pages address in Chrome on Android.
4. Open Chrome menu ⋮ → **Add to Home screen** or **Install app**.
5. Launch it from the new home-screen icon.

Keep the repository private if you do not want the source code public. A private repository may require a different hosting provider/configuration for public HTTPS hosting; do not publish personal data in the app source.

## Next development milestones
1. Add a secure backend and real AI model (API keys must never be embedded in the app).
2. Add sign-in and encrypted cloud sync.
3. Add Android notifications and user-approved scheduled routines.
4. Add calendar/email connectors with explicit permissions.
5. Package a native Android app and test on the target device.
