# ennistom81-dotcom.github.io

Hosts `/.well-known/assetlinks.json`, which lets the **My Meds** Android app
(`io.github.ennistom81dotcom.mymeds`) open https://ennistom81-dotcom.github.io/my-meds/
full screen (Trusted Web Activity) without a browser address bar.

After uploading to Google Play with Play App Signing, copy the **app signing key**
SHA-256 fingerprint from Play Console > Test and release > Setup > App integrity,
and add it to `sha256_cert_fingerprints` alongside the existing upload-key fingerprint.
