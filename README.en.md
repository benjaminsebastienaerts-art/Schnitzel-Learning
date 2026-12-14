# Schnitzel Learning

🇳🇱 Nederlandse versie: [README.md](README.md)

Learn vocabulary by typing, flashcards, multiple choice, spelling or Learn, with XP, levels and a daily streak. It works as an app: installable on phone, tablet and computer, and it works offline too.

## Install as an app

Open this link: https://tbalder.github.io/Schnitzel-Learning/ (not the zipped web app).

- **iPhone/iPad (Safari):** Share button → *Add to Home Screen*
- **Android (Chrome):** menu (⋮) → *Install app* or *Add to Home screen*
- **Windows (Chrome/Edge):** install icon on the right of the address bar
- **macOS:** Safari (Sonoma 14 or newer): *File* → *Add to Dock*. Chrome/Edge: install icon in the address bar.
- **Linux (Chrome/Chromium/Edge/Brave):** install icon in the address bar

You can also try it locally by double-clicking `index.html`. Installing and working offline don't work that way, because they need a link (https).

## What's inside

- Lists per subject (e.g. French) with chapters in them.
- Five ways to practise, in both directions or mixed:
  - **Typing:** type the answer.
  - **Flashcards:** flip the card and say whether you knew it.
  - **Multiple choice:** pick from four options. The wrong options come from your own list. Keys 1 to 4 work too.
  - **Spelling:** look at the word, hide it and type it from memory. Marked strictly, accents included.
  - **Learn:** new words start with multiple choice, then typing with the first letter, then no help. A wrong word comes back soon. You stop only when everything is learned.
- **Hints** when typing: first the first letter, then one more letter each time. Every hint costs 3 XP and the word then doesn't move up.
- Smart marking: an extra or missing accent or article, or a small typo, still counts. Want it strict? Turn on *Strict marking*.
- Multiple correct answers: put a comma between them (e.g. "pretty, nice").
- Practise only the words you haven't mastered yet.
- XP, levels, combos and a streak for days in a row.
- Paste words from Studygo or a spreadsheet (tab, `-`, `=`, `;` or `|` in between works).
- **Progress** (button at the top): how much you practised per day (last 14 days), today's and this week's numbers, how well you master each list, and your tricky words. *Practise these* trains only the tricky words.
- **Sharing lists:** see below.
- Save and restore a backup, at the bottom of the home screen.
- **Dutch and English:** switch with the *NL / EN* button at the top. New visitors with a non-Dutch browser start in English, existing users stay on Dutch. Your choice is remembered.

## Sharing a list with a classmate

Open a list and look under *Manage list* at *Share*:

- **Copy link** (on phones: *Share link*): send the link in a message. Your classmate opens it, sees a preview and presses *Add*.
- **Save file:** you get a `.json` file. Your classmate picks it under *Receive a list* on the home screen. Use this for very large lists, because a link can get too long.

Only the words are shared, not your scores. The link contains the words themselves (there is no server), so anyone with the link can read them. A link only works from the real website, not from a loose file.

## Adding words

Open a list, open a chapter and paste the words under *Paste from Studygo*:

```text
the dog	le chien
the cat	le chat
```

Complete word lists from school books are not included. They come from your own books or exports. The example list changes language along with the app as long as you haven't edited it.

## Files

- `i18n.js`: all texts in Dutch and English (changing a text? Change it in both languages)
- `index.html`, `app.js`, `styles.css`: the app itself (everything is stored in the browser on your own device)
- `manifest.webmanifest`: name, colours and icons for installing
- `sw.js`: service worker, keeps the app for offline use
- `icons/`, `icon.svg`: app icons

## Releasing a new version

If you change something yourself, raise `CACHE_VERSION` at the top of `sw.js` (e.g. `schnitzel-v9`). Otherwise you keep seeing the old version. An open app only shows the new version after one refresh. A new file that must work offline also goes in `APP_SHELL` in `sw.js`.

# AI
This is made with claude
