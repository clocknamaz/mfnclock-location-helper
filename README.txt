MFNCLOCK FREE LOCATION HELPER – SETUP

1. Create/sign in to a free GitHub account.
2. Create a PUBLIC repository named exactly: mfnclock-location-helper
3. Upload index.html from this folder to the repository root.
4. In repository Settings > Pages, choose Deploy from a branch, branch main, folder /(root), Save.
5. Wait for GitHub Pages to publish. The HTTPS address will be:
   https://YOUR-GITHUB-USERNAME.github.io/mfnclock-location-helper/
6. Open that HTTPS page once while online. Connect the phone to MFNClock Wi-Fi and open the same page again.
7. Tap Detect My Location and allow the browser permission.
8. ESP32 firmware must be updated with MFNClock_v27_3_1_FREE_GPS_BRIDGE.ino so /prayer_save accepts the helper form and shows a Hinglish success page.

IMPORTANT LIMITATIONS
- This helper does not magically guarantee offline loading on every browser. First visit requires internet. For offline reuse, the page must remain available in the browser cache; browser cache eviction is possible.
- Location permission is requested by the HTTPS GitHub Pages origin.
- The helper submits a normal top-level HTML form POST to the ESP32 HTTP endpoint. It does not use cross-origin fetch, so CORS is not required.
- Phone timezone offset is sent automatically. Verify timezone after location is saved.
- Accuracy and altitude depend on what the phone reports. This helper currently saves latitude, longitude and timezone; it does not store altitude.
- Keep the repository public so GitHub Pages is available on the free plan.
