# ¡Hola! Spanish practice

Open `index.html` by double-clicking it, or use your browser’s Open File command. Everything is inside this file: no installation, build, account, or internet connection is needed for the quiz.

The GitHub Pages version is at https://martinb35.github.io/hola/. Pages publishes from the root of `master`, so pushing updates to that branch automatically updates the site. `.nojekyll` keeps deployment as plain static HTML. Saved progress belongs to the browser and address: the hosted site and your local file have separate progress.

- Type the translation, then press **Enter** or **Check answer**. Press Enter again or **Next card** after reading the feedback.
- **I don’t know** reveals the answer and counts as incorrect. **Try again** lets you practice that card without changing its first-answer score.
- Accuracy is correct first answers divided by all graded cards. Remaining means cards not yet graded.
- The cartoon thermometer tracks consecutive correct first answers in the current round. Wrong answers or “I don’t know” reset it; practice retries don’t change it. Fireworks celebrate streaks of 5, 10, 15, and 20. Starting a round resets momentum, while reopening the file restores it. On smaller screens the thermometer and fireworks sit above the centered quiz. Reduced-motion settings replace animated fireworks with a still celebration.
- Choose **Everyday Spanish** (the original 24 phrases), **Personal Information** (17 phrases), **Feelings** (17 phrases), **Personality** (22 phrases), **Likes, Dislikes & Opinions**, **Activities & Preferences** (17 phrases), **Languages and Communities** (20 phrases), or **Pets & Descriptions** (19 phrases) under **Study set**. Each set remembers its own round, direction, typed draft, feedback, and streak. Switching back resumes that set. Existing saved progress and scores are preserved automatically.
- At the end, retry missed cards, start a fresh shuffled round, or review every phrase in the selected set. Missed-card rounds have their own scores.
- Use **Practice direction** to switch languages. Changing direction starts a new round. English → Spanish is the initial default.
- **Vocabulary** opens the complete phrase list; **Back to practice** resumes your card. Quiz feedback reveals answers only after submission; the review list is available for studying at any time.
- Progress, the selected direction, and your ten most recent completed scores are saved in this browser. Reopening the same file resumes your round, including feedback and typed text. Browser privacy settings, clearing browser data, or moving the file may remove or separate saved progress. A notice appears if storage is unavailable.
- **Hear Spanish** uses the browser’s speech synthesis. Voice availability and offline audio depend on your browser and installed voices.

On iPhone, open the file in a browser that supports local HTML. Files/Quick Look may only preview it without running JavaScript. If your iPhone won’t open local HTML interactively, serve this unchanged folder on your local network from a computer and open that address in Safari. The layout is designed for phone-sized screens.

Grading ignores accents, case, repeated spaces, periods, commas, question/exclamation marks, inverted punctuation, and ellipses. Straight and curly apostrophes are equivalent. Other spelling differences are incorrect. Both Encantado and Encantada are accepted; the slash in WhatsApp/Instagram is retained as part of that exact phrase.

In Personal Information, **Soy mexicano** and **Soy mexicana** are both accepted. For trailing ellipses, the phrase alone (for example, **Vivo en**) is accepted with or without the dots; adding an ending is optional. Fill underscores with your own words or numbers. Examples: **Nací en Madrid**, **Tengo 13 años**, or **Mi cumpleaños es el 4 de mayo**. This works in both quiz directions. Leading ellipses mark a continuation: **España** or **Soy de España** both work for **...España.** Don’t type literal underscores; unfinished answers such as **Tengo ___ años** are not complete. Grading checks the fixed vocabulary words exactly after normalization, but does not validate the meaning or spelling of your freely supplied personal details. Feedback always shows the original, correctly accented Spanish template. The original set continues accepting its unfinished phrases with or without ellipses, and now also accepts supplied endings.

Developer verification: run `node tests.cjs` (Node is only needed for tests, never for the app).

**Feelings** accepts either gender form (for example, cansado or cansada). In reverse practice, either listed English alternative works, such as calm or relaxed; formal/informal labels do not need to be typed. Ellipses and supplied endings remain optional.

**Personality** accepts either gender form where shown (for example, activo or activa), and either choice in optional expressions such as **(No) soy muy…**.

**Likes, Dislikes & Opinions** includes the 18 worksheet entries, a singular question variant, and five complete examples (24 cards). Review labels templates and shows both gusta/gustan and encanta/encantan. Quizzes use complete sentences with explicit singular or plural nouns for agreement, rather than asking you to guess from “I like…” alone. Use gusta/encanta with a singular noun or infinitive and gustan/encantan with plural nouns: the thing liked determines the form. Listed English equivalents and do not/don’t are accepted. Correct Spanish answers with missing accents receive a spelling reminder without losing points. Each category still keeps its own progress.

Likes, Dislikes & Opinions now defaults to **Basic**, the 18 worksheet entries: “I like…” → “Me gustan…”. Ellipses and underscores are optional. Worksheet (n) accepts either actual verb form. Enable **Advanced — complete sentences** for the 24 contextual practice cards. Basic and Advanced retain separate progress; previous complete-sentence rounds are preserved under Advanced.

**Activities & Preferences** covers favorite activities and reasons for choosing them. Both **porque yo soy…** and **porque yo no soy…** are accepted. The good-friend cards distinguish feminine **una buena amiga** from masculine **un buen amigo**; in English, the gender label is optional.

**Comparisons & Free Time** adds 13 worksheet pairs about likes, comparisons, reading, and leisure. Accepts le gusta/le gustan, les gusta/les gustan, tiempo libre/ocio, and he likes/she likes. Dots and blanks are optional; you can also fill them with your own words. Existing lessons and their progress are unchanged.

**Family** includes the 15 pairs from the family worksheet plus phrases for family life, pets, activities, celebrations, traditions, and personality. The new adjective cards preserve the listed gender forms, including -e variants. Accepts un hermano/una hermana and all three listed only-child forms (Soy hijo único, Soy hija única, Soy hije únique). Parenthesized dots and endings are optional. Vivo con mi is accepted as well as Vivo con mis for singular/plural family members. All existing lesson progress is preserved.

## Development and saved-progress compatibility

The app remains a standalone file with no runtime dependencies. The internal catalog now uses named card objects and permanent IDs. Existing numeric-ID saves migrate automatically; valid backup rounds are recovered before creating a new round. Invalid data is backed up under the browser storage key ending in .recovery. See [ARCHITECTURE.md](ARCHITECTURE.md) for grading rules, migration details, and browser test instructions.

Run `npm test` for regression checks. After `npm install`, `npm run test:browser` checks the deployed site in isolated desktop and tablet-touch Edge sessions. It does not use or modify your normal browser profile.

The 32 additions about descriptions, pets, activities and traditions are now a separate **Family, Pets & Traditions** lesson. **Family** retains its original 15 cards. Saved combined Family rounds are split between the lessons, preserving answers, current draft and feedback. Historical completed scores remain unchanged.

**Family Life & Descriptions** is limited to the 18 requested worksheet entries, from “En la cultura…” through “simpático/a/que”. Extra pet, activity and tradition cards have been removed. Existing progress on retained words is preserved; simpático, simpática and simpátique are accepted.

**Important People** is a separate 19-entry worksheet lesson about why family and friends matter. Accepts amigo/amiga/amigue and me ama/me quiere; template dots and endings are optional. The question uses standard Spanish “para ti” (without an accent on ti). Existing lessons and saved progress are unchanged.
