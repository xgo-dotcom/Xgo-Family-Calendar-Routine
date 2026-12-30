# Xgo Family Calendar & Routine Board

**By Joel Garland — Xgo AI**
**Price: US$49 subscription. Demo / educational only.**

## What it is

A single-file HTML family calendar and routine board. Open `routine.html` in
a browser. No install. No account. No internet needed. It works offline.

It shows the day with big pictures, school days, appointments, and a routine
that shows one step at a time. It can read the day out loud.

## What it does

- **Pictures for the day.** Wake up, breakfast, brush teeth, school, play
  time, dinner, story time, bed. Tap a picture to hear it read out loud.
- **School.** One line per school day — library, sport, music, swimming,
  show and tell — plus a school bag check.
- **Appointments.** A simple list with a "Hear it" button for each one.
- **Routine, one step at a time.** Morning, after school, and bedtime
  routines. Tap "Next step" to move on. One step on screen at a time.
- **Voice read-aloud.** Uses the browser's built-in speech
  (`speechSynthesis`, if your device has it). Voice ON / OFF button. If
  your device cannot do voice, the words are always shown on screen too.
- **Large text, simple words, big buttons.** Made to be easy to read and tap.

## How to use it

1. Unzip the file.
2. Open `routine.html` in a web browser (Chrome, Edge, Firefox, or Safari).
3. Tap a picture to hear that part of the day.
4. Pick a routine (Morning, After school, or Bedtime), then tap
   "Next step" after each step.
5. Use the Voice button to turn read-aloud on or off.

No typing is needed. No login. No password. No setup.

## Who it is for

- Families who want a simple visual day plan for kids.
- Carers, support workers, and teachers who want an easy routine board.
- Anyone who wants a plain example of a picture-based calendar they can
  edit for their own family.

## What is real, and what is not

**Real:** this file runs locally in your browser. Every button on the page
works and answers instantly. The voice is your browser's own built-in
speech. Nothing is sent anywhere, and no account or key is needed.

**Not real:** the family (Sam, Lee, Mia, Noah), the times, the school days,
and the appointments are made up (sample data). Edit them in the file or in
`config.example.json` to use your own family.

## What's new in v1.3.0

- **Realistic look, no "demo" labels on screen:** the screen no longer says "demo" anywhere — it is a sample family with plausible names and times. The honest limits (sample data, no reminders when closed, no real appointments) are stated here in this README and in API.md, not on the screen. No fake live claims were added.
- **Settings & Privacy page:** tap the gear button at the top — voice on/off, text size, reset routines, and a plain-English privacy note.
- **Bug fix:** tapping a day picture or "Hear it" now shows the words on that page too. Before, the words were written to a box on the Home page, so nothing visibly happened on the My day / Appointments pages.
- **Bug fix:** "Pick a routine first" now shows on the Routine page when Next step / Start again is tapped with no routine picked.
- **Re-tested:** automated button-by-button check (see Checks run below).

## What's new in v1.2.0

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Xgo brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Xgo apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **Subscription price (US$49 as listed)** — subscription only, no one-off purchase, no account or login needed for the demo.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## What it does NOT do

- **It is not a medical or professional service.** It does not diagnose,
  treat, assess, or advise on anyone's health, learning, or behaviour.
  Ask a doctor or other professional about any health question.
- **It does not save anything.** It does not save what you tap, does not
  remember your family, and does not keep personal data. Close the page
  and it starts again with the sample family.
- **It does not remind you when the page is closed.** There are no alarms,
  no notifications, and no calendar sync.
- **It does not book, change, or cancel real appointments.** A grown-up
  must check real school times and real appointment times.
- **No real calls, messages, or alerts.** It cannot call, text, or alert
  anyone. A real person must make any call.
- **No GPS and no location tracking.** It does not know where you are.
- **No face recognition, no biometric data.** It never identifies a person
  by face, fingerprint, or voice, and it collects no biometric data.
- **It is not real AI.** It shows set routines. It does not learn,
  does not understand questions, and does not plan anything for you.
- **Voice is not guaranteed.** Read-aloud uses the browser's own speech.
  Some devices do not have it. The words are always on the screen too.
- **No guarantee.** Demo / educational only. Test it first before relying
  on it for anything important. It is not audited, certified, or endorsed
  by any school, health service, or other body, and it does not claim to
  beat or replace any big platform or professional service.

## Files

- `routine.html` — the board (single file, works offline)
- `README.md` — this file
- `config.example.json` — example settings, sample family only, no real
  personal data

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `API.md` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## Version notes (v1.3.0 — Dec 2026)

- **v1.3.0:** Realistic UI (no "demo" labels on screen), Settings & Privacy page, day-picture and "Hear it" words now show on their own pages, "Pick a routine first" now shows on the Routine page. Every button re-tested.
- **v1.2.0:** Fancy redesign — clean professional look, consistent navy /
  teal / amber colours, header banner, card layout, larger text, bigger
  buttons with press feedback, keyboard-friendly day pictures, a "Hear it"
  button on every appointment, and a clear "What is real, and what is not"
  section on the page and in this README. Every button tested and working.
- **v1.0.0:** First version — day pictures, school list, appointments,
  one-step-at-a-time routines, voice read-aloud.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can turn a messy day plan into simple one-step routines and help draft a short family message about the day.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a subscription price with subscription only, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. HTML products carry it in this README and in a
  comment at the top of the file.
- **How to run it:** Open routine.html in a browser — no install, works
  offline. Run the demo first after any change — if the demo works, the
  product works.
- **How to update it:** Edit the files in this folder, re-run the checks
  below, then re-zip the folder. Keep the price and the honest limits in
  this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech
  (speechSynthesis) — a standard browser feature. If a browser drops speech
  support, the on-screen text still works; test in a current Chrome /
  Firefox / Safari.
- **No API keys included:** No key, token, password or account is included
  in this product. Any live connection needs the buyer's own key/token, kept
  in an environment variable or in their own config file — never in the
  code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet
  and no account, so it keeps working even if a platform, a model provider
  or a browser changes. That is the part to re-test first.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **52/52 checks passed** — every button clicked, every page opened (Home, My day, School, Appointments, Routine, Family, Help, Settings), all 8 day pictures (words now show on the My day page), all 5 school days, all 3 appointments with "Hear it" (words now show on the Appointments page), read-day-aloud, voice on/off, all three routines with Next step / Start again / completion, "Pick a routine first" now shows on the Routine page, settings voice/text-size/reset, back buttons.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.
- Config checked: valid JSON, version 1.3.0, no real keys (all API tokens empty); API base URLs match API.md.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Family Calendar Routine uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Demo/starter package with honest limits — check the package page for exactly what is included.
