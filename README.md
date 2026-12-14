# Français A1 Trainer

A study tool for beginner French (CEFR level A1) that runs in the browser, on a laptop or a phone. It gathers verb conjugations, vocabulary, grammar rules, everyday phrases and pronunciation in one place, structured along the lessons of the A1 course I took at RWTH Aachen.

**Live demo:** https://timon-drs.github.io/french-a1-trainer/

![Grammar tab with verb conjugations](docs/grammar.png)

## The problem

In a beginner course the material is spread over the textbook, handouts and your own notes. Before a test or a speaking exercise you need one quick place to check a conjugation, look up a word or practise a dialogue, often on your phone during class.

## Features

- **Verb conjugation**: present-tense tables for être, avoir, s'appeler, aller, pouvoir, vouloir, faire, venir and regular -er verbs, with example sentences
- **Vocabulary**: 169 French–German flashcards in 12 topics (greetings, family, places, directions, numbers …). Tap a card to reveal the translation, filter by topic or search in both languages
- **Grammar**: articles, pronouns, possessives, adjective agreement, plurals, the three question types, negation, prepositions of place and with countries, the imperative and telling the time
- **Speaking**: short model dialogues and useful phrases for introducing yourself, talking about likes, asking for directions and making plans
- **Pronunciation**: intonation, rhythm, silent final letters and liaison, [y] vs [u], vowel combinations and the French alphabet
- **Works on phones**: responsive layout, and direct links to a section (for example `#vocab` or `#grammar`) to share in class

<img src="docs/mobile-vocab.png" alt="Vocabulary tab on a phone" width="300">

## How it is built

A single HTML file with plain HTML, CSS and JavaScript: no framework, no build step, no tracking. The vocabulary is a JavaScript array that is filtered and rendered on the client. Hosted on GitHub Pages.

Run it locally by opening `index.html` in a browser.

## Background

Built for my French course at RWTH Aachen; the teacher still uses it with her current classes.

Built with [Claude Code](https://claude.com/claude-code).
