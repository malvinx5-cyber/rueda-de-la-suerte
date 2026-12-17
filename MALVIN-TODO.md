# Rueda de la Suerte — status & Malvin's brief steps (Dec 16, 2026)

## Done by Muse
- Full app built: ~/workspace/rueda-de-la-suerte/ (Capacitor 8.7, same cloud route as Spanish Kids Game)
- Spanish-first wheel: names one per line, spin tick sound + fanfare, confetti, winner popup, remove winner, shuffle/sort/clear, winners list
- Bundle ID com.marvelousautonj.ruedadelasuerte, icon + splash generated, iOS deployment target 15.0, SceneDelegate (no launch-crash repeat)
- AdMob plugin @capacitor-community/admob@8.5.1 integrated, banner at bottom, ATT prompt text in Spanish — currently Google TEST ad IDs so it can be test-built safely
- codemagic.yaml ready (same App Store Connect integration "codemagic"), listing + privacy policy drafted in listing/ and docs/
- Local tests passed: JS syntax, winner-selection math (2–24 entries), cap sync finds AdMob plugin

## Malvin must do (brief, ~10 min total)
1. **AdMob account** (no AdMob account on file): go to admob.google.com, sign in with malvinx5@gmail.com, accept terms, add app "Rueda de la Suerte" (iOS, not yet on App Store), create a Banner ad unit. Send Muse the App ID (ca-app-pub-...~...) and Banner unit ID (ca-app-pub-.../...) — these are public IDs, safe to paste in chat. Muse swaps out the test IDs and rebuilds.
   - Note: AdMob payments need his tax/bank info in AdSense/AdMob payments profile — he enters that himself on Google's site.
2. **App Store Connect**: create new app "Rueda de la Suerte" (bundle ID above, SKU rueda-de-la-suerte) — or approve Muse doing it in browser with saved Apple login malvinx5@gmail.com. Apple Developer membership already paid/active to ~Dec 3, 2027; Paid Apps Agreement already Active.
3. **Codemagic**: add the GitHub repo as a new app (or approve Muse in browser) and start first build; provisioning profile for the new bundle ID must exist (Codemagic ios_signing can fetch/create with the App Store Connect integration).
4. **TestFlight test on his iPhone**: spin, check sound + banner, send screen recording (Apple asked for one last time under Guideline 2.1 — pre-empt it in Review Notes).
5. Approve listing text/screenshots, then submit for review.

## Do NOT submit with Google test ad IDs — swap in step 1 first.
