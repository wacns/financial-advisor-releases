# FinancialAdvisor changelog

Public release history. Application source remains private.

## 1.10.1

Undoing a delete without a connection now leaves everything as it was.

### What's Changed

- Keep other devices' changes when a delete is undone offline \(1.10.1\) by @wacns in [#83](https://github.com/wacns/Financial-Advisor/pull/83)

### Release highlights

- Fix deleting something without a connection and then undoing it. The app sent both later, which could put an old copy over a newer change from another device. Now nothing about that record is changed.
- Fix a record with a large photo that could be lost: you deleted it without a connection, undid that, and the app closed before it connected.
- Fix the message "Not on the server yet", which could appear on a slow phone just after your changes were saved.

### Installers

APK/AAB, EXE and AppImage/DEB are version 1.10.1. An iPhone that has 1.9.0, 1.9.1 or 1.10.0 gets this version as an update inside the app: open it, close it and open it again, or use Settings > App updates. A new iPhone installs the unsigned IPA of [1.9.0](https://github.com/wacns/financial-advisor-releases/releases/tag/v1.9.0) first, and that then updates itself. There is no Mac desktop app: on a Mac, use the website.

### Known limitations

- If you save something else between deleting and undoing without a connection, or the app had already tried to send the delete, both are still sent, as before.
- If another device deleted the same record in the meantime, it stays deleted.
- If a phone's secure storage fails while you undo a delete, and the app closes or you are signed out before the storage works again, the restored record can still be deleted later. In most such cases 1.10.0 loses it too.
- The fix was tested in browsers and with automated tests of the phone's storage. It has not been tried on a real phone.
- Two devices that save in the same instant can still overwrite each other.
- The IPA requires signing before installation, and desktop builds are unsigned.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.10.0...v1.10.1

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.10.0

Start fresh: remove your history and keep your accounts, or clear everything.

### What's Changed

- Add Start fresh: a new start, or everything cleared by @wacns in [#79](https://github.com/wacns/Financial-Advisor/pull/79)
- Prepare 1.10.0 by @wacns in [#80](https://github.com/wacns/Financial-Advisor/pull/80)

### Release highlights

- Start fresh in Settings > Data. **New start** removes your transactions and payment history. Accounts keep today's balances and points, and budgets, bills, categories and settings stay. Debts and installments that are paid off go as well.
- **Clear all** removes every record and setting of your own workspace. Your sign-in, language and theme stay.
- Both show what goes, offer a backup and ask once more. Undo is there for a few seconds afterwards. Later, only a backup brings the records back.
- Accounts shared with other people stay as they are.
- After a new start, a CSV file with older rows asks before it adds them, because your balances may already include them.

### Installers

APK/AAB, EXE and AppImage/DEB are version 1.10.0. An iPhone that has 1.9.0 or 1.9.1 gets this version as an update inside the app: open it, close it and open it again, or use Settings > App updates. A new iPhone installs the unsigned IPA of [1.9.0](https://github.com/wacns/financial-advisor-releases/releases/tag/v1.9.0) first, and that then updates itself. There is no Mac desktop app: on a Mac, use the website.

### Known limitations

- Start fresh needs a connection. Without one, nothing changes and the app says so.
- Update all your devices before you start fresh. A device with an older version can show project milestones you already paid as open, and a change that waits on it without a connection can bring a record back.
- Start fresh was tested in browsers and on an Android emulator. It has not been tried on a real phone, on an iPhone or in the packaged desktop apps.
- When you delete something without a connection and then undo it, the delete is still sent together with the undo. This can overwrite a newer change from another device, and a record with a large photo can be lost if the app closes before it connects. Earlier versions do this too.
- Two devices that save in the same instant can still overwrite each other.
- The IPA requires signing before installation, and desktop builds are unsigned.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.9.1...v1.10.0

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.9.1

A Done button on iPhones that saved a form too early is gone.

### What's Changed

- Build the iPhone file on Codemagic when GitHub has no free Mac by @wacns in [#75](https://github.com/wacns/Financial-Advisor/pull/75)
- Run the iPhone checks on Macs that can compile the app by @wacns in [#76](https://github.com/wacns/Financial-Advisor/pull/76)
- Show one Done above the iPhone's number keyboard by @wacns in [#77](https://github.com/wacns/Financial-Advisor/pull/77)
- Prepare 1.9.1 by @wacns in [#78](https://github.com/wacns/Financial-Advisor/pull/78)

### Release highlights

- Fix the number keyboard on iPhones. Amount fields showed two Done buttons above it: the upper one closed the keyboard, and the lower one saved the form, even when it was not finished. Only the upper one is left.
- Nothing else in the app changes. On Android, Windows, Linux and the website, this version works like 1.9.0.

### Installers

APK/AAB, EXE and AppImage/DEB are version 1.9.1. An iPhone that has 1.9.0 gets this version as an update inside the app: open it, close it and open it again, or use Settings > App updates. A new iPhone installs the unsigned IPA of [1.9.0](https://github.com/wacns/financial-advisor-releases/releases/tag/v1.9.0) first, and that then updates itself. There is no Mac desktop app: on a Mac, use the website.

### Known limitations

- The change was tested on an iPhone simulator. It has not been tried on a real iPhone.
- An expense that was saved too early with the lower Done stays as it is. Open it to correct or delete it.
- The IPA requires signing before installation, and desktop builds are unsigned.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.9.0...v1.9.1

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.9.0

Personal money for each person, a new look on every page, and a change that could be lost while saving is fixed.

### What's Changed

- Add a Codemagic build for the iPhone file by @wacns in [#67](https://github.com/wacns/Financial-Advisor/pull/67)
- Bump node-forge from 1.4.4 to 1.5.0 by @dependabot[bot] in [#68](https://github.com/wacns/Financial-Advisor/pull/68)
- Use tar 8 and node-gyp 13 for desktop packaging by @wacns in [#69](https://github.com/wacns/Financial-Advisor/pull/69)
- Show what each person has left in cash and on the card by @wacns in [#70](https://github.com/wacns/Financial-Advisor/pull/70)
- Redesign every page for phones, save at once, and correct the money rules by @wacns in [#72](https://github.com/wacns/Financial-Advisor/pull/72)
- Prepare 1.9.0 by @wacns in [#73](https://github.com/wacns/Financial-Advisor/pull/73)

### Release highlights

- Plan personal money inside the budget. Each person gets an amount for the month, split between cash and card, and the app shows what is left for each.
- Redesign every page for phones: large titles, grouped lists, sheets that can be dragged closed, light and dark in step with the device, and short, calm motion that follows the setting for reduced motion.
- Take a delete back with Undo. Only an account and a project still ask first.
- Fix a change that was lost when you opened another page while it was being saved. This happened in 1.8.0 and earlier.
- Keep working with a poor connection on phones. The last known data opens at once, and unsaved changes stay on the device until they are saved.
- Pause and resume subscriptions correctly. What came up during a pause is no longer owed.
- Read bank messages and notes more carefully. When two numbers could be the amount, the app asks instead of guessing, and "BD", dinars, riyals and dirhams are read as the right currency.
- Fix money details in transfers, loan repayments, projects, tags and CSV files.
- Restore backups of up to 64 MB.

### Installers

APK/AAB, unsigned IPA, EXE and AppImage/DEB are version 1.9.0. The IPA for iPhones is added after the other files. There is no Mac desktop app: on a Mac, use the website. On phones, install the new app file: this version can't arrive as an update inside 1.8.0.

### Known limitations

- The changes were tested in browsers and on an Android emulator. They have not been tried on a real phone, on an iPhone or in the packaged desktop apps.
- Until every device has 1.9.0, a device with 1.8.0 still shows the months of a paused subscription as owed.
- With a month that does not start on day 1, one salary month can stay empty once after the update.
- Two devices that save in the same instant can still overwrite each other.
- The new Arabic wording has not been checked by an Arabic reader yet.
- The IPA requires signing before installation, and desktop builds are unsigned.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.8.0...v1.9.0

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.8.0

Arabic now covers the whole app, every page has a tidier layout, and problems that left the app blank are fixed.

### What's Changed

- Record the 1.7.2 release by @wacns in [#50](https://github.com/wacns/Financial-Advisor/pull/50)
- Make the iPhone compiler cache work by @wacns in [#51](https://github.com/wacns/Financial-Advisor/pull/51)
- Update dependencies: Firebase, Electron 45.3 and tools \[ios\] by @wacns in [#54](https://github.com/wacns/Financial-Advisor/pull/54)
- Stop the device checks waiting for nothing \[ios\] by @wacns in [#53](https://github.com/wacns/Financial-Advisor/pull/53)
- Fix the Google sign-in browser test by @wacns in [#55](https://github.com/wacns/Financial-Advisor/pull/55)
- \[ios\] Keep amounts whole, fit phones and mirror Arabic pages correctly by @wacns in [#56](https://github.com/wacns/Financial-Advisor/pull/56)
- Move to Node 26 \[ios\] by @wacns in [#57](https://github.com/wacns/Financial-Advisor/pull/57)
- \[ios\] Translate the texts that still showed in English in Arabic by @wacns in [#58](https://github.com/wacns/Financial-Advisor/pull/58)
- \[ios\] Start in the language used last by @wacns in [#60](https://github.com/wacns/Financial-Advisor/pull/60)
- Fix the blank app after saving a weekly or yearly subscription by @wacns in [#59](https://github.com/wacns/Financial-Advisor/pull/59)
- \[ios\] Show the remaining error messages in Arabic, and split tags on the Arabic comma by @wacns in [#61](https://github.com/wacns/Financial-Advisor/pull/61)
- Let manual exchange rates be saved with all their decimals by @wacns in [#62](https://github.com/wacns/Financial-Advisor/pull/62)
- Show a message when a page cannot be drawn, instead of a blank app by @wacns in [#63](https://github.com/wacns/Financial-Advisor/pull/63)
- Release and merge without waiting for a Mac by @wacns in [#66](https://github.com/wacns/Financial-Advisor/pull/66)
- Prepare 1.8.0 by @wacns in [#65](https://github.com/wacns/Financial-Advisor/pull/65)

### Release highlights

- Translate the texts that still showed in English in Arabic mode, including error messages and the loading and lock screens. Typed tags can also be separated by the Arabic comma.
- Start in the language used last on the device, from the loading and sign-in screens on.
- Tidy the layout of every page: amounts stay on one line, text is easier to read, delete buttons are red, and buttons, filters and the menu fit phones better.
- Mirror Arabic pages correctly. Some rows were turned around twice.
- Make dialogs, lists and progress easier to use with a keyboard or a screen reader on the web and desktop.
- Fix the blank app after saving a weekly or yearly subscription.
- Fix manual exchange rates, which could not be saved with more than three decimals.
- Show a message with "Try again" and "Go to backup" when a page can't be shown, instead of a blank app.
- Update Firebase in the phone apps, Electron to 45.3 in the desktop app, and other dependencies.

### Installers

APK/AAB, unsigned IPA, EXE and AppImage/DEB are version 1.8.0. The IPA for iPhones is added after the other files. There is no Mac desktop app any more: on a Mac, use the website. On phones, install the new app file: this version can't arrive as an update inside 1.7.2.

### Known limitations

- The changes were tested in browsers, on an Android emulator and on an iPhone simulator. They have not been tried on a real phone or in the packaged desktop apps.
- The new Arabic wording has not been checked by an Arabic reader yet.
- Google sign-in was tried on an iPhone with an earlier version. It has not been tried on an Android phone or in the desktop app.
- On phones, creating an account by email and opening its confirmation link have not been tried on a real device. The link stops working if you start another sign-in before opening it.
- The IPA requires signing before installation, and desktop builds are unsigned.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.7.2...v1.8.0

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.7.2

Signing in works on phones, and the sign-in page no longer overlaps itself on narrow screens.

### What's Changed

- Align hosted migration history and restore deployment attribution by @wacns in [063ccdf](https://github.com/wacns/Financial-Advisor/commit/063ccdf0280834bc34f545c49fca1283cf4eafaa)
- Record verified v1.7.1 release and production checks by @wacns in [62daf12](https://github.com/wacns/Financial-Advisor/commit/62daf1232bf4f0aa959ee1bfbf5580be13af4875)
- Fix Settings crash when leaving the demo by @wacns in [88e8a9f](https://github.com/wacns/Financial-Advisor/commit/88e8a9f1b7544eb0eb247eef6f0a094b497796e9)
- Add TypeScript conversion design by @wacns in [#3](https://github.com/wacns/Financial-Advisor/pull/3)
- Add an all-rights-reserved notice for the source code by @wacns in [7e01393](https://github.com/wacns/Financial-Advisor/commit/7e01393c4c0bd98da394a4413a4bbf348786d41d)
- Bump fast-uri from 3.1.8 to 3.1.9 by @dependabot[bot] in [#1](https://github.com/wacns/Financial-Advisor/pull/1)
- Fix open dependency alerts and configure Dependabot by @wacns in [#4](https://github.com/wacns/Financial-Advisor/pull/4)
- Bump js-yaml from 4.3.2 to 5.5.0 in /desktop by @dependabot[bot] in [#5](https://github.com/wacns/Financial-Advisor/pull/5)
- Dependabot: keep Expo SDK pins and update Firebase packages together by @wacns in [#13](https://github.com/wacns/Financial-Advisor/pull/13)
- Bump the tooling group across 1 directory with 2 updates by @dependabot[bot] in [#9](https://github.com/wacns/Financial-Advisor/pull/9)
- Bump the expo-sdk group across 1 directory with 7 updates by @dependabot[bot] in [#14](https://github.com/wacns/Financial-Advisor/pull/14)
- Bump the firebase group with 2 updates by @dependabot[bot] in [#15](https://github.com/wacns/Financial-Advisor/pull/15)
- Bump the actions group across 1 directory with 3 updates by @dependabot[bot] in [#8](https://github.com/wacns/Financial-Advisor/pull/8)
- Bump electron-updater from 6.8.9 to 6.8.11 in /desktop by @dependabot[bot] in [#6](https://github.com/wacns/Financial-Advisor/pull/6)
- Bump electron from 44.9.3 to 45.0.0 by @dependabot[bot] in [#10](https://github.com/wacns/Financial-Advisor/pull/10)
- Run device checks on main and its pull requests; apply Expo patches \[ios\] by @wacns in [#16](https://github.com/wacns/Financial-Advisor/pull/16)
- Bump terser from 5.51.2 to 5.51.4 by @dependabot[bot] in [#32](https://github.com/wacns/Financial-Advisor/pull/32)
- Bump websocket-driver from 0.7.5 to 0.8.3 by @dependabot[bot] in [#33](https://github.com/wacns/Financial-Advisor/pull/33)
- Bump node-forge from 1.4.0 to 1.4.4 by @dependabot[bot] in [#34](https://github.com/wacns/Financial-Advisor/pull/34)
- Bump cross-spawn from 7.0.6 to 7.1.2 by @dependabot[bot] in [#35](https://github.com/wacns/Financial-Advisor/pull/35)
- Bump vite from 8.3.5 to 8.4.4 by @dependabot[bot] in [#37](https://github.com/wacns/Financial-Advisor/pull/37)
- Fix Google sign-in and email sign-up on phones by @wacns in [#44](https://github.com/wacns/Financial-Advisor/pull/44)
- Stop the welcome panel covering the sign-in form on narrow screens by @wacns in [#45](https://github.com/wacns/Financial-Advisor/pull/45)
- Prepare 1.7.2 by @wacns in [#46](https://github.com/wacns/Financial-Advisor/pull/46)
- Don't run the device checks twice for the same content \[ios\] by @wacns in [#47](https://github.com/wacns/Financial-Advisor/pull/47)

### Release highlights

- Fix Continue with Google and creating an account by email in the phone apps. Both stopped with "undefined is not a function" before contacting the server.
- Fix the sign-in page on narrow screens, where the green welcome panel covered the top of the form.
- Fix a crash in Settings when leaving the demo.
- Update the desktop app to Electron 45 and its updater to 6.8.11.
- Update Expo SDK 58 to its current patch versions, and update other dependencies, including security fixes.
- Convert the app, the desktop shell and the build scripts to TypeScript. This isn't meant to change how anything works.

### Installers

APK/AAB, unsigned IPA, EXE, DMG/ZIP and AppImage/DEB are version 1.7.2. On phones, install the new app file: this version can't arrive as an update inside 1.7.1.

### Known limitations

- Google sign-in was tried on an iPhone. It has not been tried on an Android phone or in the desktop app.
- On phones, creating an account by email and opening its confirmation link have not been tried on a real device. The link stops working if you start another sign-in before opening it.
- The IPA requires signing before installation, and desktop builds are unsigned. macOS updates remain manual.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.7.1...v1.7.2

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.7.1

AI funding choices, a budget-feature audit and clearer release names.

### What's Changed

- Document verified 1.7.0 releases and ChatGPT plan registration in [1e0ede7](https://github.com/wacns/Financial-Advisor/commit/1e0ede72fdd505c6063a044dd27e1ffd3ff9c039)
- Add assistant funding choices and version-tag release titles in [3fe9023](https://github.com/wacns/Financial-Advisor/commit/3fe90232c8c52006dbdcb49af9771c9956d02589)

### Release highlights

- Add separate local, ChatGPT-subscription foundation, hosted prepaid and bring-your-own-key assistant choices.
- Add session-only OpenAI API and Vercel AI Gateway keys with explicit provider-charge consent; exclude credentials from prompts, financial data and backups.
- Add a private prepaid-credit ledger with trusted grants, atomic request reservations, duplicate-request protection, usage metadata and idempotent settlement/refunds. Purchases and hosted pricing remain disabled until configured.
- Add approval-gated Continue with ChatGPT sign-in and explicit identity-linking foundations using Supabase custom OIDC and existing web/native PKCE callbacks. Subscription inference still needs the approved connection contract.
- Reset charge acceptance when provider/model/key or the hosted quote changes; never switch funding options automatically.
- Use version tags as release display names, such as v1.7.1, including notes-only title corrections. Preserve signing and prerelease status.
- Document the uploaded Budget Tracker feature comparison with current capabilities, gaps, alternative designs and recommended implementation order.

### Installers

APK/AAB, unsigned IPA, EXE, DMG/ZIP and AppImage/DEB are version 1.7.1. Public downloads contain installers and metadata; application source remains private.

### Known limitations

- ChatGPT identity sign-in is disabled until OpenAI approval and Supabase provider setup are verified. ChatGPT subscription inference is a separate pending integration, not an active billing fallback.
- Hosted AI requires the owner's Gateway key/model and a versioned per-question credit price. No pricing, payment provider or credit purchase flow has been chosen. No real credits or paid provider requests were issued during implementation tests.
- BYOK is session-only; provider availability, model support and API billing depend on each user's own account. Failed provider calls may still be charged by the provider.
- Credit settlement interrupted by a function/database outage may need administrative reconciliation. Recent request status is available; payment webhooks and automated abandoned-reservation recovery are not implemented.
- The budget comparison recommends future drafts, formulas, PDF reports and scoped sharing; those recommendations are not implemented by this release.
- Signing and physical-device limitations remain: IPA requires signing before installation; desktop builds are unsigned, and native installation, notifications, microphone/Shortcuts and update delivery require device testing.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.7.0...v1.7.1

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.7.0

Walletry-inspired finance tools across the shared web, mobile and desktop interface.

### What's Changed

- Document public installers and verified update downloads by @wacns in [d86b9d0](https://github.com/wacns/Financial-Advisor/commit/d86b9d006c7571ad7136cd6c4458813626551634)
- Publish mobile release installers to public downloads repository by @wacns in [2a247bd](https://github.com/wacns/Financial-Advisor/commit/2a247bda484eb8b7a19a6ed5955af9329a503a78)
- Read newly created release drafts through release listing by @wacns in [2a78c47](https://github.com/wacns/Financial-Advisor/commit/2a78c47ecaade4f33ed7a6ca029fd0b6081f78ba)
- Document public mobile downloads and verified publication by @wacns in [ab4a046](https://github.com/wacns/Financial-Advisor/commit/ab4a0466801d38a168b83e8548546245b10ec450)
- Keep mobile and desktop installers together in unified releases by @wacns in [193110f](https://github.com/wacns/Financial-Advisor/commit/193110fea727b1b31d528dd4a0a2d8cad2bf20d9)
- Document unified release and verified consolidation by @wacns in [cf0281c](https://github.com/wacns/Financial-Advisor/commit/cf0281c7fae966368a42d4e0a90f1c67d028f549)
- Publish versioned release changelogs with public history links by @wacns in [4ba9442](https://github.com/wacns/Financial-Advisor/commit/4ba94421a8be3b77e821d0b6dc8a7a95882353ba)
- Record verified public changelog publication by @wacns in [c0f163b](https://github.com/wacns/Financial-Advisor/commit/c0f163b9f84dbeb303856af37fb7aae84ad440ff)
- Generate release changelogs from verified commits and merged pull requests by @wacns in [6e3f3f4](https://github.com/wacns/Financial-Advisor/commit/6e3f3f49825f7f3408be267e13c1a4fc6c8bb787)
- Record verified commit and PR release history by @wacns in [b31785d](https://github.com/wacns/Financial-Advisor/commit/b31785dab09b62e67b2a2be9f4d99b10647f4e0e)
- Add Walletry-inspired organization, commitments and shared accounts by @wacns in [9a3c4b8](https://github.com/wacns/Financial-Advisor/commit/9a3c4b84990bc70d93a8da80a5f356971420ce35)
- Keep captured currency labels aligned with reviewed accounts by @wacns in [2f620c5](https://github.com/wacns/Financial-Advisor/commit/2f620c5b9cd8aed5c82d13a373e92fd6e4ca14b8)
- Document new finance tools and optional assistant setup by @wacns in [6bd64c2](https://github.com/wacns/Financial-Advisor/commit/6bd64c2f7ec7ff4c246b6a6c6494ca9ec5bff09f)
- Fix Xcode Shortcuts source paths and verify native build inputs by @wacns in [3be71ea](https://github.com/wacns/Financial-Advisor/commit/3be71eaa6777a179a98653cce151b72ca3e1ceed)
- Align plan category defaults with visible and imported choices by @wacns in [cb4e94e](https://github.com/wacns/Financial-Advisor/commit/cb4e94e45c451a119878012002199d0f09bf6272)

### Release highlights

- Add customizable account colors/icons, a default entry account, optional exclusion from tracked totals and reward-point tracking.
- Add payee/payer directories and colored tag management with searchable linked transactions.
- Add pinned entries, day grouping, location/receipt metadata and filters for dates, amounts, contacts, tags and multiple accounts.
- Add rolling report ranges, multiple-account charts and payee reports; show budget days remaining, daily allowance and limit warnings.
- Add dedicated subscriptions, trial/renewal tracking and billing intervals such as every three or six months.
- Add finite installment plans with exact thousandth-unit allocation, payment progress and remaining totals. Distinguish a real expense from marking an already-recorded payment paid; reversing an expense restores its balance and reopens the tracker occurrence.
- Add shared accounts with owner/editor/viewer access, expiring single-use invitations, an activity history and conflict-aware editing. Shared balances are independent of personal workspaces.
- Add a currency calculator, reviewed reference-rate refresh with saved history and an external ATM map search.
- Add local text capture, duplicate protection and editable review drafts; support device speech capture in new iOS/Android builds and compatible browsers.
- Add local money insights and an optional authenticated cloud assistant with explicit sharing consent, aggregate-only optional summaries, bounded usage and validated suggestions. The assistant cannot write financial records.
- Add iOS Shortcuts for payment text and expense drafts, plus reviewed capture URLs on both mobile platforms.
- Preserve existing personal records, balances and backups; older workspaces gain empty feature collections.

### Installers

| Platform | Format | Version |
| --- | --- | --- |
| Android | APK / AAB | 1.7.0 |
| iOS | Unsigned IPA | 1.7.0 |
| Windows | EXE | 1.7.0 |
| macOS | DMG / ZIP | 1.7.0 |
| Linux | AppImage / DEB | 1.7.0 |

### Known limitations

- Preview signing remains unchanged: Android uses the testing key unless a release keystore is configured; iOS requires signing before installation; Windows/macOS signing is not configured.
- Native speech and iOS Shortcuts require these new binaries; an OTA update cannot add native permissions or code. Physical-device microphone, Shortcuts, push and installation checks remain separate from successful compilation.
- Cloud AI stays unavailable until the server has an AI Gateway key and a supported model configured. Local capture and insights work without it. Provider calls may incur charges; no key or budget is automatically created.
- Currency quotes are reference rates, not bank settlement rates. Shared accounts track a collaborative ledger and do not connect to a bank or combine personal ledgers.
- Apple Watch/visionOS apps, iOS WidgetKit/Control Center widgets and Live Activities are not included. Android's existing quick-entry/template widgets remain available.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/desktop-v1.6.1...v1.7.0

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.6.1

FinancialAdvisor preview for Android, iOS, Windows, macOS and Linux.

### What's Changed

- Document published cross-platform preview and verified release checksums by @wacns in [4ec8d16](https://github.com/wacns/Financial-Advisor/commit/4ec8d16cd3a0be0fc10601f4f5cd2019451a3a78)
- Add credential-safe update connection diagnostics by @wacns in [367381e](https://github.com/wacns/Financial-Advisor/commit/367381ef29ed5c53f6aab06107418d67b6c63fb7)
- Connect desktop updates to public installers repository by @wacns in [ef59f9b](https://github.com/wacns/Financial-Advisor/commit/ef59f9ba542b5febcfa36bbc4cdbcee3db055433)

### Release highlights

#### Added

- Public downloads for Android APK/AAB, unsigned iOS IPA, Windows EXE, macOS DMG/ZIP and Linux AppImage/DEB in one release.
- A public automatic-update feed included in Windows NSIS and Linux AppImage v1.6.1 installers.
- Separate checksum lists for desktop and mobile downloads.

#### Improved

- Consolidated mobile and desktop downloads into one release page, with each file's actual build version preserved.
- Release publishing verifies mobile files against their original checksums and rejects replacements with different contents.
- Desktop releases also attach the current existing mobile build to the same release.

#### Update instructions

- Install desktop v1.6.1 manually once when upgrading from v1.6.0 to connect to the public update feed.
- Windows NSIS and Linux AppImage check for updates and download them in the background. Save your work before choosing **Restart and install update** in Settings.
- Compatible mobile JavaScript updates use the Expo preview channel. Native changes require a new APK/IPA.

### Downloads

| Platform | File | Actual build version |
| --- | --- | --- |
| Android | APK / AAB | 1.6.0 |
| iOS / iPadOS | Unsigned IPA | 1.6.0 |
| Windows x64 | EXE | 1.6.1 |
| macOS Intel / Apple Silicon | DMG / ZIP | 1.6.1 |
| Linux x64 | AppImage / DEB | 1.6.1 |

Download files from **Assets** below. The existing mobile binaries are unchanged; their filenames and embedded versions remain v1.6.0. Verify desktop downloads with `SHA256SUMS.txt` and mobile downloads with `MOBILE-SHA256SUMS.txt`.

### Mobile installers

The Android preview uses the Expo testing key. Its AAB is for build testing and must not be submitted to Google Play with that key. The iOS IPA is unsigned and requires signing before installation on a device.

### Known limitations

- Windows and macOS preview installers are unsigned. macOS updates remain manual until signing is configured.
- DEB upgrades use the newer package; automatic Linux updates use AppImage.
- Mobile update publishing and runtime compatibility were verified; physical-device update delivery still needs testing.
- These are preview builds. Successful packaging and update downloads do not establish store approval or installation on every operating system.

**Full Changelog**: https://github.com/wacns/Financial-Advisor/compare/v1.6.0...desktop-v1.6.1

Source commit, PR and comparison links require access to the private source repository.

[Public release history](https://github.com/wacns/financial-advisor-releases/blob/main/CHANGELOG.md)

## 1.6.0

Initial cross-platform installer preview, published on 2026-10-19. These changes are included in the unified v1.6.1 downloads.

### What's Changed

#### Added

- Android APK/AAB, unsigned iOS IPA, Windows EXE, macOS DMG/ZIP and Linux AppImage/DEB packaging.
- An Electron desktop app that bundles the shared React interface and local receipt OCR assets.
- Desktop system-browser sign-in, an isolated renderer and sandboxed web content.
- Expo Updates with runtime fingerprint compatibility and preview/production publishing channels.
- Update checking and restart controls in Settings.

#### Fixed

- Android release builds now use the runner's installed SDK rather than Google's retired SDK tools package.
- App-owned Firebase notification metadata explicitly resolves the Android manifest merge conflict.
- The unsigned iOS build configures Firebase as static frameworks and disables the conflicting Firebase Swift Package Manager integration.

### Preview status

The Android preview uses a testing key, the iOS IPA is unsigned, and Windows/macOS signing is not configured. Desktop v1.6.0 had no default public update feed; install desktop v1.6.1 to enable supported automatic updates. Physical-device and OS installation checks remain separate from successful compilation.
