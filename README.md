English | [Русский](docs/README.ru.md) | [Español](docs/README.es.md) | [中文](docs/README.zh.md) | [Deutsch](docs/README.de.md)

# SubPass

**Apple Wallet-style subscription & balance runway tracker — 100% local, zero-backend**

> Know how many charges your balance will cover, and when to top it up.

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.16-06B6D4?logo=tailwindcss&logoColor=white)
![htm](https://img.shields.io/badge/htm-3.1.1-673AB8)
![Lucide](https://img.shields.io/badge/Lucide-0.469.0-F56565)
![Build](https://img.shields.io/badge/build-none-brightgreen)
![Data](https://img.shields.io/badge/data-100%25_local-blue)

A single-page web app for people who pay for subscriptions from a prepaid balance, such as Apple ID. No backend, no account, no build step.

## Features

- **Apple ID balance control.** See how long the money will last, which charge will fail first and how much is missing.
- **Several wallets.** Apple ID, Google Play, bank card, PayPal, cash and more, each with its own forecast. Deleting a wallet moves its subscriptions to another one (same currency if possible) and can be undone; the only wallet can’t be deleted. Open a card to top up, edit or delete the wallet right under it. Standard wallet names (Cash, Bank card and so on) follow the interface language; names you type stay as they are.
- **“What if” slider.** Try a top-up amount before you pay it.
- **Subscriptions.** 30-day, 365-day and trial billing cycles; “Charged” and “Skip” buttons with undo.
- **Analytics.** Monthly and yearly spending and the money to set aside for the next 30 days.
- **Calendar reminders.** Choose which subscriptions to include, then export an `.ics` file for Apple or Google Calendar.
- **Quick presets.** Popular services, including SoundCloud Go+, Apple TV+, Xbox Game Pass, PlayStation Plus, Discord Nitro and Microsoft 365, fill in an approximate US price and billing cycle.
- **Home screen icon.** Add the page to the iOS or Android home screen and open it like an app. Tap the Wallets tab again to return to the card stack.
- **Three currencies.** €, $ and ₽ with exchange rates you set yourself; converted amounts are marked “≈”.
- **Five languages.** English, Russian, Spanish, Simplified Chinese and German, detected from the browser.
- **Light and dark themes**, mobile-first layout from 320 px.

## Privacy

- Your data lives only in your browser’s `localStorage`. There is no server and no analytics.
- A Content Security Policy (`connect-src 'none'`) blocks the page from making network requests with your data.
- The internet is needed only to load the libraries from a CDN (unpkg.com and cdn.tailwindcss.com).
- The app does not connect to Apple or any payment service: you enter balances yourself.
- Clearing site data erases everything, so export a JSON backup from Settings now and then.

## Getting started

Download or clone the repository, then open `index.html` in a modern browser. That’s it.

To serve it locally instead:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open <http://localhost:8000>.

To look around first, press **Load demo data** on the empty Wallets screen.

## Project layout

| | |
|---|---|
| `index.html` | the whole app |
| `CLAUDE.md` | rules for working on the code (in Russian) |
| `docs/` | translated documentation |
