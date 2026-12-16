# Lola · Rekindle

A hands-on demo and pitch for Lola, a prototype for practising the words your family says at home, built for the F26 Designathon.

## What it does

Lola helps people who hear a heritage language at home say more of it themselves. It works in three steps:

- **Preserve:** family members record the phrases they actually use (in the private prototype; this public demo uses sample phrases).
- **Revisit:** you hear a phrase, say it back, and save your practice.
- **Share:** you bring a familiar phrase to the table.

The prototype supports Spanish, Urdu and Polish. The pitch says the guided flow was tested in a browser, and that the next test is whether someone uses a practised phrase in conversation.

## Try it

- Demo: https://muchachoinc.github.io/lola-rekindle-demo/
- Pitch: https://muchachoinc.github.io/lola-rekindle-demo/pitch.html

## Screenshots

![Home screen, Talking with Papá: 1 of 4 sample phrases marked I can say, and a link to the family archive](img/map.jpg)

![La caja de recuerdos, the family archive, listing sample phrases grouped by who would say them](img/archive.jpg)

![Recap screen after practising a sample phrase, showing the rehearsed score moving from 55 to 89](img/recap.jpg)

## Privacy

This public demo has no real voice recordings and no personal data. Every phrase is a sample, the guided scores are rehearsed, and "Hear a computer voice" uses your browser's built-in text-to-speech. The demo never asks for your microphone. Nothing you do is sent to a server: the demo has no backend, no sign-in, no analytics and no cookies. The family recordings made during the Designathon are kept private and were never added to this repository.

## What's in this repo

This is the built demo only: `index.html`, `pitch.html`, `img/` and the compiled files in `assets/`. The source code lives in a separate private repository. The `.nojekyll` file stops GitHub Pages from running Jekyll on the files, and the demo page (`index.html`) carries a `noindex` robots tag.

## Reporting a problem

If you spot something in this repository that looks private or unsafe, please open an issue or see [SECURITY.md](SECURITY.md).

## Built with

- React, which appears in the compiled JavaScript bundle (`assets/index-uaYsnR_2.js`).
- Inter and Kalam fonts, which are bundled in `assets/`.

## Team

Ricardo (research and pitch), Aydin (product design), Conrad (tech lead), as credited on the pitch page.
