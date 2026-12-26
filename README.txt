ABC Bubble Pop PWA

Files:
- index.html: game
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icons/: app icons

IMPORTANT iPhone installation:
1. Upload the contents of this folder to an HTTPS host (for example, GitHub Pages).
2. Open the hosted URL in Safari on the iPhone.
3. Tap Share -> Add to Home Screen.
4. Launch from the new Home Screen icon once while online so the service worker caches the game.
5. It can then run offline.

The ZIP itself cannot be installed directly as an iPhone PWA. iOS requires HTTPS for service worker/PWA installation. Letter speech uses the browser SpeechSynthesis API; some HTML viewer apps do not expose it. Test in Safari after hosting.
