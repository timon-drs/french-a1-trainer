# French Verb Trainer (A1)

A browser-based trainer for the 33 French verbs of a beginner course (CEFR A1). The tool generates German sentences, you translate them into French, and it checks your answer. It covers the present tense, passé composé, futur proche and the imperative, each also in the negative. The interface is in German, because it was built for German-speaking students.

**Live demo:** https://timon-drs.github.io/french-a1-trainer/

![Sentence training: a German sentence to translate, checked answer](docs/sentence-training.png)

## The problem

Conjugation tables are easy to read and hard to produce. In a test you have to build the whole sentence yourself: choose the auxiliary (avoir or être), agree the participle, place *ne … pas* correctly, and get the elision (*je n'ai pas*) and the accents right. Printed exercises run out quickly and give no immediate feedback.

## Features

- **Sentence training** (`#saetze`): random German sentences across the chosen tenses, persons and verb groups, with an optional share of negated sentences. The tool:
  - accepts both *il* and *elle*, and the masculine and feminine participle;
  - marks an answer that is right apart from the accents as "almost" instead of wrong.
- **Table training** (`#tabelle`): fill in the full conjugation of one verb, choose the auxiliary for the passé composé, and type the participle and the imperative.
- **Error deck** (`#fehler`): every wrong answer from the session is collected as a flash card to repeat at the end.
- **Overview** (`#verben`): all 33 verbs, grouped into regular -er/-ir/-re verbs, -er verbs with spelling changes (*j'achète*, *nous mangeons*, *je paie*) and irregular verbs. Tap a verb to see every form, including the negation.
- **Accent buttons** for à â é è ê ë î ï ô ù û ç, so the trainer also works on a keyboard without a French layout.
- **Works on phones**: the layout adapts, and tables scroll inside their card.

![Table training with checked answers](docs/table-training.png)

## How it is built

A single HTML file in plain HTML, CSS and JavaScript, with no framework, no build step and no tracking.

- **Generated sentences:** they are not stored as fixed text. Each verb is a small data record (present-tense forms, participle, auxiliary, imperative, and matching German forms). Generators assemble the French and the German sentence from it, including:
  - negation;
  - reflexive pronouns;
  - elision (*je → j'*, *ne → n'*);
  - participle agreement after être.
- **Answer checking:**
  - The input is normalised: case, punctuation, apostrophe variants and hyphens are ignored.
  - It is compared against all accepted forms. Optional endings like *allé(e)s* become regular expressions.
  - If that fails, it is compared again without accents, so a missing accent counts as "almost" rather than wrong.
- **Header:** a small WebGL shader draws a waving tricolour. It falls back to a static gradient when WebGL is unavailable and stays still when the system asks for reduced motion.
- **Hosting:** GitHub Pages.

Run it locally by opening `index.html` in a browser.

![Verb overview](docs/overview.png)

## Background

Built for my French course at RWTH Aachen; the teacher still uses it with her current classes.

Built with [Claude Code](https://claude.com/claude-code).
