# Pihulka Check — public pages

The Pihulka Check privacy policy, terms of use and support page, in Ukrainian and English. GitHub Pages builds it
straight from `main` with Jekyll; there is no build step of our own.

| Page | Source |
| --- | --- |
| `/uk/privacy/` | `uk/privacy.md` |
| `/en/privacy/` | `en/privacy.md` |
| `/uk/support/` | `uk/support.md` |
| `/en/support/` | `en/support.md` |
| `/uk/terms/` | `uk/terms.md` |
| `/en/terms/` | `en/terms.md` |
| `/uk/delete-account/` | `uk/delete-account.md` |
| `/en/delete-account/` | `en/delete-account.md` |

Links between pages are relative, so the site works on `<owner>.github.io/<repo>/`
now and on our own domain later without changes.

## Changing the policy

- Both languages change together, section for section.
- The version is the date under the heading. It is written once, in
  `_config.yml` (`privacy_version`, and `privacy_version_date` for the words in
  each language); the pages read it from there. The app sends it as
  `user_consent.version` when someone registers, so a new version means a new
  date in `_config.yml` and the same date in the app.
- Before changing a published version, copy it to `uk/privacy/<old version>.md`
  (and `en/…`) with `permalink: /uk/privacy/<old version>/` and
  `home: ../../../`. The archive sits one level deeper, so a relative link in
  the text (such as `../terms/`) needs one more `../`. A consent recorded
  against that version has to stay provable.
- Section 5 lists every service that receives data. When the backend's services
  change, section 5 changes with them.
- A change that touches health data needs consent again in the app.

## Changing the terms of use

The same rules as the policy: both languages together, the version is
`terms_version` (and `terms_version_date`) in `_config.yml`, the app sends the
same date for `terms`, and a published version is copied to
`uk/terms/<old version>.md` (and `en/…`) before it changes, with the same
front matter and the extra `../` as a policy archive. An archived pair links
across to each other's archive (the 2026-12-01 terms to the 2026-12-01 policy
and back): those are the versions a person accepted together.

The terms cover both stores: section 10 says where the right to use the app
comes from (Apple's EULA for the App Store, these terms for Google Play), and
section 11 has Apple's and Google's parts.

## The support address

`support_email` in `_config.yml`; every page and the footer read it from there.

## Changing the support page

The FAQ describes how the app behaves, so it changes with the app: button and
section names, repeat defaults, the reset-code lifetime. Both languages together.

## Before a release: what the pages promise

The pages describe the app as it is released, and some of it is still being
built. Before each release, check every line below against the app; a promise
the release does not keep is softened here first (and, in the policy, under a
new version).

| The pages say | Where | In the code |
| --- | --- | --- |
| An unanswered reminder repeats until 23:59 of its day, every hour by default; 20 min, 40 min or 2 h to choose | support, "How to stop the repeats" | `DEFAULT_REMINDER_SETTINGS` in pihulka-check-be `src/types/reminder-settings.ts`; `DEFAULT_REMINDER_SETTINGS` and `REPEAT_INTERVAL_CHOICES` in pihulka-check-mobile `src/libs/settings/settings-store.ts`; `REPEAT_UNTIL_TIME` in `src/libs/doses/expand.ts` |
| "Account" → "Delete account" removes the data from the server; "Account" is the card with the email at the top of Settings | support; delete-account; privacy, summary and section 8 | Backend: `DELETE /users/me`. App: `deleteAccount` in pihulka-check-mobile `src/libs/authentication/session.ts`; `src/features/Settings/AccountScreen.tsx`, opened by `components/AccountCard.tsx` |
| An account is created from the "Sign in" card at the top of Settings, then "Create one" on the sign-in screen | support, "Do I need an account?" | App: `src/features/Settings/components/AccountCard.tsx` (`settings.account.guestTitle`) and `src/features/Account/SignInScreen.tsx` (`account.signIn.toSignUp`) in pihulka-check-mobile |
| Signing in brings medications, schedules and history back; sync between phones | support; privacy, summary | Backend: `/sync/snapshot`. App: `pullSnapshot` in pihulka-check-mobile `src/libs/sync/sync.ts` |
| Signing out leaves the data on the phone, and reminders keep working | privacy, section 4 | App: `signOut` in pihulka-check-mobile `src/libs/authentication/session.ts` only ends the session |
| History older than 90 days loads from the server | privacy, section 4 | App: not built yet |
| The reset code is valid for 15 minutes; sessions last 30 days | support; privacy, section 6 | pihulka-check-be `src/auth` |
| Push only with an account and notifications allowed; signing out takes the phone's token off the server | privacy, summary, sections 2, 3.2, 4 | App: pihulka-check-mobile `src/libs/push`. Backend: `PUT` / `DELETE /notifications/devices` |
| Push carries no medication data; the only push today is the test one the person asks for | privacy, summary, sections 2 and 5 | Backend: `POST /notifications/test` is the only sender, with a fixed text (`TEST_PUSH`) |
| A push token Apple or Google no longer accepts is deleted at once | privacy, section 6 | Backend: `PushService.sendToUser` deletes the devices Expo reports as `DeviceNotRegistered`, on either platform |
| Android push goes through Expo and Google FCM; the app sends Google the token and a Firebase installation ID, nothing else | privacy, summary, section 5 | App: `google-services.json` and `expo-notifications` in pihulka-check-mobile `app.json`; no other Firebase SDK |
| An account is deleted by email, without the app, within 7 days | delete-account; privacy, summary and section 8 | No admin endpoint: whoever reads the support inbox deletes the `user` row (everything else cascades) |
| At most 60 reminders ahead on iPhone and Android; a notification asks to open the app when they run low | support, "Reminders don't arrive" | App: `NOTIFICATION_BUDGET` in pihulka-check-mobile `src/libs/reminders/planner.ts`, `REFILL_NOTIFICATION_ID` in `notification-ids.ts` |
| The buttons on a reminder — "Taken", "Snooze", "Skip", and "Done" first on a habit's — open the app and record the answer, on both platforms | support, "How to stop the repeats" | App: `registerDoseCategory` and `DOSE_ACTIONS_OPEN_APP` in pihulka-check-mobile `src/libs/reminders/category.ts`; the `today.take`, `today.done`, `today.snooze` and `today.choose.skip` texts |
| A dose with no answer by the end of its day is marked "No answer" | support, "How to stop the repeats" | App: the `today.status.missed` text; pihulka-check-mobile `src/libs/doses/missed.ts` |
| Settings has the "Will reminders arrive" check: "Notifications", then "Sound and banner" (iPhone) or "Exact time" (Android), "Turn on" on a row with a problem, and "Send a test reminder" | support, "Reminders don't arrive" | App: pihulka-check-mobile `src/features/Settings/components/ReminderCheck.tsx`, `sendTestReminder` in `src/libs/reminders/test-reminder.ts`, and the `settings.check.*` texts |
| Android asks for notifications on the first saved medication or habit, or on "Turn on" in the "Notifications" row of the check; after two refusals only the phone's settings, which the same "Turn on" opens | support, "Reminders don't arrive" | App: `ensureNotificationPermission` and `getNotificationPermission` in pihulka-check-mobile `src/libs/reminders/permission.ts`; `src/features/Settings/useNotificationPermission.ts` and `components/ReminderCheck.tsx` |
| Android's "Alarms & reminders" is offered right after notifications are allowed, shown as the "Exact time" row of the check in Settings with "Turn on", and the reminders are planned again once it is allowed | support, "Reminders don't arrive"; terms, section 5 | App: `modules/pihulka-alarms`, `src/libs/reminders/exact-alarms.ts`, `offerExactAlarms` in `permission.ts` (the `settings.exactAlarms.*` texts), `src/features/Settings/components/ReminderCheck.tsx` (the `settings.check.exactAlarms*` texts), `EXACT_ALARMS_STORAGE_KEY` in `reconciler.ts` |
| Two Android channels, "Dose reminders" and "Routines" (habits such as brushing teeth): heads-up, sound, vibration | support, "Reminders don't arrive" | App: `src/libs/reminders/channels.ts` and the `reminders.channel.*` texts |

## Preview locally

```bash
gem install jekyll kramdown-parser-gfm webrick
jekyll serve   # http://localhost:4000
```
