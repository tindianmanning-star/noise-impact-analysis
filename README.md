# Noise & Impact Monitor

Standalone Android-installable Progressive Web App. This is an independent project and is not part of the Scotchmans Creek Golf Club website or repository.

## Features
- Live relative microphone level and peak in dBFS
- Heuristic transient/impact event detection
- Local event log with timestamps and manual observations
- CSV and JSON export
- Installable PWA shell with offline app assets
- Optional vibration and screen wake lock where supported

## Deploy
1. Enable GitHub Pages in repository Settings → Pages and choose GitHub Actions.
2. The workflow deploys the site after a push to main.
3. Open https://tindianmanning-star.github.io/noise-impact-analysis/ in Chrome on Android and choose Install app / Add to Home screen.

## Use and limitations
Microphone access requires HTTPS and browser permission. Keep the app in the foreground. Readings are relative dBFS, not calibrated dBA/dBC or regulatory measurements. Event detection is heuristic and cannot identify a source, person, intent, or prove responsibility. Phone microphones and room conditions affect results. This PWA is not a reliable 24/7 background monitor.

Audio analysis and metadata remain in the browser; no cloud upload or speech recognition. Protect exports and follow applicable privacy and consent requirements. Use a calibrated sound-level meter for compliance measurements.