# Lola · Rekindle

A hands-on demo and pitch for Lola, a prototype for practising the words your family says at home, built for the F26 Designathon.

## What it does

Lola helps people who hear a heritage language at home say more of it themselves. According to the pitch page, it works in three steps:

- **Preserve:** family members record the phrases they actually use.
- **Revisit:** you hear a phrase, say it back, and save your practice.
- **Share:** you bring a familiar phrase to the table.

The prototype supports Spanish, Urdu and Polish. The pitch says the guided flow was tested in a browser, and that the next test is whether someone uses a practised phrase in conversation.

## Try it

- Demo: https://muchachoinc.github.io/lola-rekindle-demo/
- Pitch: https://muchachoinc.github.io/lola-rekindle-demo/pitch.html

<!-- The links above only work once GitHub Pages is enabled for this repo (Settings > Pages > Deploy from a branch > main, / (root)). -->

## Screenshots

![Home screen, Talking with Papá: 2 of 9 phrases marked I can say, and a link to the family archive](img/map.jpg)

![La caja de recuerdos, the family archive, listing Papá's voice notes with play buttons](img/archive.jpg)

![Recap screen after practising a phrase, showing the score moving from 55 to 89](img/recap.jpg)

## What's in this repo

This is the built demo only: `index.html`, `pitch.html`, `img/` and the compiled files in `assets/`. The source code lives in a separate private repository. The `.nojekyll` file stops GitHub Pages from running Jekyll on the files, and both pages carry a `noindex` robots tag.

## Built with

- React, which appears in the compiled JavaScript bundle (`assets/index-uaYsnR_2.js`).
- Inter and Kalam fonts, which are bundled in `assets/`.

<!-- TODO: add the build tool and other dependencies once they can be confirmed from the source repo. -->

## Team

Ricardo (research and pitch), Aydin (product design), Conrad (tech lead), as credited on the pitch page.
