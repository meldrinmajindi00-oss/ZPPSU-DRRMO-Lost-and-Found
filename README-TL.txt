ZPPSU DRRMO LOST & FOUND — STANDALONE ANDROID APK PROJECT

Kasama sa project na ito ang original HTML app na binalot sa Android WebView.
Standalone/offline mode ito: walang INTERNET permission ang Android app. Ang data
ay local sa bawat phone/browser storage at hindi kusang nagsi-sync sa ibang device.

PAANO MAKUHA ANG APK (gamit ang GitHub Actions)
1. I-extract ang ZIP.
2. Gumawa ng GitHub repository at i-upload ang lahat ng laman ng folder na ito.
   Siguraduhing kasama ang hidden folder na .github/workflows.
3. Sa repository, buksan ang Actions tab.
4. Piliin ang workflow na “Build Android APK”.
5. Pindutin ang Run workflow (o mag-push ng commit sa main branch).
6. Kapag successful, buksan ang natapos na workflow run.
7. Sa Artifacts, i-download ang ZPPSU-DRRMO-Standalone-APK.
8. I-extract ang downloaded artifact ZIP; nasa loob ang app-debug.apk.
9. I-transfer sa Android phone at i-install. Maaaring hingin ng Android ang pahintulot
   na mag-install mula sa file manager/browser na ginamit.

NOTE
- Hindi pa kasama rito ang signed release APK. Debug APK muna ito para sa testing.
- Dahil standalone/offline, magkakahiwalay ang data ng bawat phone.
- Huwag burahin ang app data kung kailangan pang panatilihin ang locally saved records.
