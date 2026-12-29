# NutriSimple PWA

A phone-first, minimalist nutrition tracker designed to run in Safari and be added to the iPhone Home Screen.

## Deploy from your iPhone (no Mac)

### Option A: GitHub Pages (free static hosting)
1. Sign in or create an account at https://github.com/ in Safari.
2. Create a new public repository named `nutrisimple`.
3. Open the repository, choose **Add file → Upload files**, and upload every file in this folder (including the PNG icons).
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/nutrisimple/`.

### Add it to your iPhone Home Screen
1. Open the published HTTPS URL in Safari (not an in-app browser).
2. Tap the Share button.
3. Choose **Add to Home Screen**.
4. Keep **Open as Web App** enabled if shown, then tap Add.

## What works in this starter
- Daily calorie and macro dashboard
- Breakfast, lunch, dinner, and snack diary
- Manual food entry
- Barcode lookup and product search using Open Food Facts
- Serving-size amount in grams/ml (nutrition scaled from per-100g values)
- Editable calorie and macro goals
- Local browser storage and basic offline app shell

## Barcode scanner notes
- Camera scanning requires the app to be served over HTTPS and permission granted in Safari.
- Scanner library is loaded from a CDN, so the first scanner use needs an internet connection.
- Open Food Facts data can be incomplete or missing. Values are shown per 100 g/ml and scaled to the amount you enter; this is not necessarily the manufacturer's serving size.
- Product search and barcode lookup need an internet connection.
- The food diary is stored only in this browser on this iPhone. Clearing Safari website data can remove it. It does not yet sync between devices or create user accounts.

## Next improvements
- User accounts and secure cloud sync
- Weight tracking and charts
- Saved/favorite foods and custom recipes
- Serving-size presets and nutrition label editing
- Data export and privacy policy
