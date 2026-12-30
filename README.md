# Gyaan

A phone app for swiping through short, surprising facts, one full screen at a time. Each day has a small set that ends, with recall questions mixed in. It is plain HTML, CSS and JavaScript, so there is nothing to build.

## Try it

Double-click `index.html`. Your progress and any facts you add are kept in that browser. Opened as a Claude artifact, the same files also save online and follow you between devices.

## Put it online

In the GitHub repository, open **Settings, Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. GitHub shows the address after a minute or two.

## Add facts

Facts live in `facts.js`, one per line:

    id|topic|picture|Wikipedia page|headline|the fact|question|right answer;wrong;wrong

Start a new batch with the date, and give every fact an id that has never been used. Saves and quiz results point at ids, so never change or reuse one. Don't use `|` inside the text, or `;` inside an answer.

## Where things are

- `index.html`: the app, its styles, and the list of topics with their colours (`TP`)
- `facts.js`: the facts
- `art.js`: the small drawings, each with a name that a fact can use
