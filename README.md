# CashBuddy PH — Android starter project

Green Android prototype with:
- Home dashboard
- Rewarded-ad integration placeholder
- Demo referral code
- Wallet withdrawal preview (minimum ₱500; proposed maximum ₱1,000,000)
- Transaction-history placeholder
- GitHub Actions workflow that builds and uploads a debug APK

## Build from an Android phone (no laptop required)
1. Download this ZIP and extract it using your phone's Files app.
2. Create/sign in to a GitHub account in your browser.
3. Create a new repository named `CashBuddyPH`.
4. Upload the **contents** of this folder to the repository, preserving folder paths (including `.github/workflows/build-apk.yml`).
5. Open the repository's **Actions** tab. If prompted, enable Actions.
6. Select **Build CashBuddy PH APK**, tap **Run workflow**, then open the completed run.
7. In **Artifacts**, download `CashBuddyPH-debug-apk`. Extract the artifact ZIP; it contains `app-debug.apk`.
8. Tap the APK to install. Android may ask you to allow your browser or Files app to install unknown apps. Only install APKs you built and trust.

## Important production limitations
This is a UI prototype only. It does not connect to an ad network, backend, authentication, referral attribution, GCash, or any payout provider. The demo buttons do not create earnings or send money. Do not claim real cash earnings until the business model and all integrations are approved, funded, tested, and compliant with applicable laws and provider policies.

For rewarded ads, use only an ad network's permitted rewarded format and follow its current policy. Do not incentivize ad clicks or invalid traffic. Do not credit rewards based solely on client-side callbacks; verify rewards server-side. GCash payout requests require an authorized payment arrangement and secure server-side ledger.
