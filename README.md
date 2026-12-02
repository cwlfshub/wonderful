# Air Draw Snowflake Studio - standalone

Files:
- index.html
- style.css
- app.js

## Run
Camera access normally requires HTTPS, or localhost during development. Do not double-click index.html and expect camera access to work in every browser.

For local testing, serve this folder from localhost, for example with VS Code Live Server. Then open the localhost URL in Chrome or Edge.

For a phone, deploy the three web files to an HTTPS host and open that HTTPS address on the phone. Allow camera permission when prompted.

## Dependency
The page loads MediaPipe Hands from jsDelivr at runtime, so an internet connection is required for hand tracking.
