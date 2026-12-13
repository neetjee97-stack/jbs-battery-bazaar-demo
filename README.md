# J.B.S Battery Bazaar — Demo Android App

This is a Flutter demo source project with sample products, category browsing, search, cart quantity controls, mock checkout/order preview, and Admin/Dealer dashboard preview entries.

## Build APK in GitHub Actions (phone-friendly after repository setup)
1. Create a GitHub repository named `jbs-battery-bazaar-demo`.
2. Upload the contents of this ZIP to the repository root (including `.github`).
3. Open the repository's **Actions** tab.
4. Select **Build JBS Battery Bazaar Demo APK** and press **Run workflow** (or push to `main`).
5. When the workflow completes, open its run and download the artifact named `jbs-battery-bazaar-demo-apk`.
6. Extract the artifact ZIP to get `app-release.apk`, then install it on an Android phone. Allow installation from the browser/files app if Android asks.

## Demo limitations
- Product catalogue and prices are sample data.
- OTP login, payment processing, order fulfilment, live inventory, and real admin/dealer access are not connected.
- The order screen is a local preview, not a real order service.
git --version
git init -b main
git add .
git commit -m "Initial JBS Battery Bazaar demo"
git remote add origin https://github.com/YOUR_USERNAME/jbs-battery-bazaar-demo.git
git push -u origin main
