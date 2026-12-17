# Rush Rounds, iOS app project

This wraps your game (`Resources/index.html`) in a full-screen iOS app (WKWebView).
An .ipa has to be compiled with Apple's tools, so it can't be produced on Linux.
Pick one of the two ways below.

## Option A: No Mac (GitHub Actions builds the .ipa for you, free)

1. Create a new GitHub repository and upload everything in this folder (including the hidden `.github` folder).
2. Open the repo's **Actions** tab, choose **Build unsigned IPA**, press **Run workflow**.
3. After a few minutes, download **RushRounds-ipa** from the run page. Inside is `RushRounds.ipa`.
4. The .ipa is **unsigned**. Install it on your iPhone with a free tool that signs it with your Apple ID:
   Sideloadly (Windows/Mac) or AltStore. Free Apple IDs expire the app after 7 days (re-sign to renew).

## Option B: You have a Mac with Xcode

1. `brew install xcodegen`
2. In this folder run `xcodegen generate`, then open `RushRounds.xcodeproj`.
3. In Xcode, select the RushRounds target, then Signing & Capabilities, pick your Team.
4. Plug in your iPhone and press Run. For an .ipa: Product, Archive, Distribute App.

## Notes about the game inside the app

- **Leaderboard:** the game calls `/api/public/leaderboard` on whatever site hosts it. Inside the app there is no such site,
  so it shows "this device only". If you host the game online, put that address (for example `https://yourgame.com`)
  in `Sources/Info.plist` under `RRApiBase` and the leaderboard works in the app too.
- **Sign-in:** Supabase sign-in works. The "confirm your email" link opens in Safari, so then return to the app and sign in.
- **Saved progress:** stored in the app's local storage (and in Supabase if signed in).
- **App Store:** to publish, you need a paid Apple Developer account, an app icon, and a proper signing setup.
  Apple may also reject apps that are only a website wrapper, so the game would need to feel like a real app (it mostly does).
- Change the app name or bundle ID in `project.yml` / `Sources/Info.plist`.
