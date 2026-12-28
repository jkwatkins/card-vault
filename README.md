# Card Vault (business)

Email/password accounts + cloud inventory (Firebase).

## Open app

https://htmlpreview.github.io/?https://raw.githubusercontent.com/jkwatkins/card-vault/main/index.html

## One-time Firebase setup

1. https://console.firebase.google.com → Create project
2. Build → Authentication → Sign-in method → Email/Password → Enable
3. Build → Firestore Database → Create database (start in test mode for setup)
4. Project settings (gear) → Your apps → Web → Register app → copy the `firebaseConfig` object
5. Open the app link → paste config → Save & reload
6. Create account with business email + password

## GitHub Pages (optional permanent URL)

Repo Settings → Pages → Deploy from branch → main → / (root)
Wait a few minutes: https://jkwatkins.github.io/card-vault/
If 404, Pages is not finished deploying yet.
