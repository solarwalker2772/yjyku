JARVIS FINAL VERSION

Files:
- index.html: dashboard and voice interface
- manifest.webmanifest: installable web-app metadata
- sw.js: basic offline shell cache

Run/host:
1. Upload all three files to the same folder in your GitHub Pages repository.
2. Enable GitHub Pages in repository Settings > Pages.
3. Open the HTTPS GitHub Pages URL in Chrome.
4. Allow microphone permission when prompted.
5. In Chrome's address bar, use the Install icon or menu > Cast, save and share > Install page as app (wording can vary).

Voice:
- Tap the central JARVIS core or Start Listening.
- It listens for one utterance. When speech ends, the browser finalizes recognition; a short silence timeout also submits the recognized words.
- It then runs simple commands or sends other questions to the AI endpoint.
- Voice replies use the browser's speech synthesis.

IMPORTANT AI CONNECTION:
The interface is ready to call a secure HTTPS backend. Set window.JARVIS_API_URL to your backend endpoint before the app script runs. The endpoint should accept POST JSON {"message":"..."} and return JSON {"reply":"..."}.
Do NOT put an AI provider secret/API key in index.html or a public GitHub repository. GitHub Pages is static hosting and cannot safely hide secrets. A genuine AI answer engine requires a private backend and an eligible account/API setup. No AI provider account has been created or connected in this package.

Limitations:
- Voice recognition requires a supported browser, internet access in most cases, and microphone permission. Chrome desktop is recommended.
- Websites open in new browser tabs. ChromeOS does not generally let an ordinary website launch arbitrary installed Android apps.
- Alarms and timers are browser-page features. Keep JARVIS open; they may not fire if Chrome is closed, the device sleeps, or the OS suspends the page.
- Weather is fetched from Open-Meteo every 10 minutes using approximate Sarjapur coordinates.
- The interface adapts to smaller screens; at 1920x1080 it is designed as a single-screen dashboard.
