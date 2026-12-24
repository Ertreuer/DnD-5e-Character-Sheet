# D&D Character Sheet Generator

A single-file web app that helps new and experienced players create a D&D character following the 2024 rules.

## Features

- **Quick Start:** answer four simple questions and get a playable level 1 character
- **Species, classes, backgrounds and subclasses** from the 2024 Player’s Handbook
- **Ability scores:** point buy, 4d6 drop lowest, or standard array
- **Automatic calculations:** modifiers, saves, skills, HP, AC, initiative and spell slots
- **PDF import and export** with a fillable character sheet that you provide
- **Local characters** without export
- **Prompt generator:** builds a rules question about your character for Claude or ChatGPT

## Getting started

Open `index.html` in a modern browser. There is no build step. An internet connection is needed to load the PDF library (pdf-lib 1.17.1 from cdnjs).

To host it with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select your branch and the root folder.

## Privacy

Characters and your blank PDF template are stored in your browser only. Clearing browser data deletes them. The prompt generator sends nothing by itself; data leaves the page only when you open or paste the prompt into an AI service.

## Known limitations

- PDF field mapping follows the 2014 sheet layout, so some fields of the 2024 sheet may stay empty. It has not been tested with real PDFs yet.
- Quick Start packages are simplified.
- Eldritch Knight and Arcane Trickster spell slots, expertise and subclass features are not filled in.
- Species traits are not filled in.

## Disclaimer

Unofficial fan project, not affiliated with or endorsed by Wizards of the Coast. No official character sheet is included. Please check rules against your books.

## Credits

Made by Ertreuer, made with AI.
