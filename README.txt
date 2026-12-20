TWO-MINUTE WORD — ANDROID PWA (VIDEO PRACTICE EDITION)

WHAT'S NEW
- Live front-camera preview inside the app.
- Tap Enable front camera to request camera + microphone permission.
- Start Speaking begins the two-minute timer, speech transcription, and local video recording (when camera is enabled).
- Pause pauses the video recording as well as the speaking timer.
- At the end, review the recorded clip, save it to your phone, or delete it.
- The latest clip is stored in this browser's IndexedDB on this device and restored when you reopen the app.
- No video is automatically uploaded or sent to a server.

INSTALL ON ANDROID
1. Host the contents of this folder on a static HTTPS website (for example, GitHub Pages).
2. Open the HTTPS URL in Chrome on Android.
3. Tap Enable front camera and grant camera/microphone permission when prompted.
4. Use Chrome menu (three dots) > Install app / Add to Home screen.

IMPORTANT LIMITATIONS & PRIVACY
- HTTPS is required for camera access and PWA installation (localhost is an exception for testing).
- Video recording uses the browser's MediaRecorder API. Most modern Android Chrome versions support WebM recording; browser/device support can vary.
- The app stores the latest clip in browser storage on this device. Clearing site data, uninstalling the PWA, or browser storage eviction can delete it. Save the video to your phone if you want a separate copy.
- The app does not perform AI facial-expression or body-language analysis locally. To obtain AI video critique, use Save video to phone and attach the clip to a ChatGPT conversation when you choose. The clip is not uploaded automatically.
- Existing speech critique still depends on the original app's configured AI endpoint/API key. The source currently has an empty API key and uses its fallback coaching report unless a secure backend is configured. Do not place a private API key in public client-side HTML.
- Browser speech recognition may send audio to the browser provider for transcription depending on the browser implementation; the video clip itself is not uploaded by this app.
- Video/audio recording requires your consent and may be subject to local laws and workplace rules. Record only yourself or people who have agreed.
- Tailwind and Google Fonts are loaded from CDNs, so internet access is needed for the full original styling.
