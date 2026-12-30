# Huh

<img src="logo.svg" alt="" width="72">

A phone app for swiping through short, surprising facts, one full screen at a time, in an endless feed. New and unread facts come first, with a recall question every few cards. **Explore** shows every fact as a grid you can search and filter. It is plain HTML, CSS and JavaScript, so there is nothing to build.

## Try it

Double-click `index.html`. Your progress and any facts you add are kept in that browser. Opened as a Claude artifact, the same files also save online and follow you between devices.

## Put it online

In the GitHub repository, open **Settings, Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. GitHub shows the address after a minute or two. Open it on your phone and use **Add to Home Screen** to get the app icon.

On GitHub Pages, progress and any facts you add stay in that one browser. They don't sync between devices.

## Add facts

Facts live in `facts.js`, one per line:

    id|topic|picture|Wikipedia page|headline|the fact|question|right answer;wrong;wrong

Start a new batch with the date, and give every fact an id that has never been used. Saves and quiz results point at ids, so never change or reuse one. Don't use `|` inside the text, or `;` inside an answer.

## Where things are

- `index.html`: the app, its styles, and the list of topics with their colours (`TP`)
- `facts.js`: the facts
- `art.js`: the small drawings, each with a name that a fact can use
- `logo.svg`, `icon-*.png` and `manifest.webmanifest`: the logo and the Home Screen icon
