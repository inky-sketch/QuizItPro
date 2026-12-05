# QuizItPro
App and this readme is 100% vibe coded.

Visit it at: https://inky-sketch.github.io/QuizItPro/

A free, single-file flashcard and study app in the style of Quizlet. It runs entirely in the browser and is built to be hosted on GitHub Pages. There is no server, no account and no build step.


FEATURES

Study modes
- Flashcards: review mode and self-assess mode, shuffle, swap or mix term and definition sides, starred-only deck, star the current card.
- Learn: multiple choice, written or mixed questions. Choose to answer with definitions, terms or both, set how many correct answers master a term, shuffle, auto-continue, starred-only. Practice missed terms at the end.
- Test: a multiple-choice exam with instant grading. Answer with definitions, terms or a mix.
- Match: timed matching game with three difficulties.
- Blast: asteroid typing game.
- Block Blast: block puzzle where you answer a question after every three tiles placed.
- Memory Grid: flip tiles to find term and definition pairs.

Term side options
- Flashcards, Match, Blast and Block Blast can swap which side is shown, or mix both sides at random.
- Test can answer with definitions, terms or a mix.
- Learn can answer with definitions, terms or both.

Progress
- Every mode saves its progress automatically, including when you leave the page, switch tabs or close the browser.
- Sessions resume where you left off. The set page shows an "In progress" badge on each mode and a "Reset all" link.
- Progress is cleared when a session finishes, when the set is deleted, or when an edit makes it stale.

Sets and folders
- Create and edit sets with images (upload, paste a URL, or search Wikimedia Commons from inside the editor).
- Rearrange cards with the up and down buttons or by dragging the handle. Sort cards by term, definition, starred, reversed or shuffled.
- Star cards in the editor, on the set page or while you practice.
- A warning appears if you try to leave the editor with unsaved changes.
- Suggestions while you type a definition: real dictionary definitions (dictionaryapi.dev), a Wikipedia summary as a fallback, and matching definitions from your other sets.
- Organize sets into folders. Open, rename, delete and add sets to folders.
- Merge two or more sets into a new one, with duplicate handling and an optional delete of the originals.
- Sort the library by oldest, newest, A-Z, Z-A or most terms.

Settings
- Theme: light, dark or follow your device.
- Accent color: presets or any custom color.
- Font, text size, rounded or square corners.
- Content width and density.
- Sound effects and reduced motion.
- Everything applies instantly and is saved on your device.

Sharing, import and export
- Publish a set as a link through a GitHub gist. The link stays the same when you update the set.
- Open links, short codes or offline codes shared by others. Sets you open from a link update automatically.
- Import terms by pasting text from Word, Excel or Quizlet (tab, comma or dash separated), or from a JSON file.
- Export a single set or back up all your data as JSON.


HOW TO HOST IT ON GITHUB PAGES

1. Create a new repository on GitHub (public).
2. Upload index.html to the root of the repository.
3. Go to Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", select your main branch and the root folder, then Save.
4. After a minute or two the app is live at https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

To update the app later, replace index.html in the repository with the new version.

You can also open index.html directly from your computer. Everything works except shared links, which only work from a hosted address.


WHERE YOUR DATA LIVES

Everything is stored in your browser's local storage on the device you use. Nothing is sent to a server unless you publish a set or use the lookup features described below.

- Clearing your browser data deletes your sets and settings. Use "Backup All Data" in the sidebar regularly.
- Sets do not sync between devices on their own. To move sets, use Backup and Import, or publish a set and open its link on the other device.
- Saved progress and appearance settings are also stored locally. They are not included in backups.


SHARING SETUP (OPTIONAL)

Publishing a set needs a GitHub personal access token.

1. Open the Account tab, or press Share on a set.
2. Follow the link to create a token on GitHub with only the "gist" permission.
3. Paste the token into the app and press Connect.

The token is stored only in your browser and can only touch your gists. You can revoke it any time at github.com/settings/tokens. Published sets are stored as unlisted gists on your GitHub account. Short codes are kept in a small public gist called "QuizIt short codes", which you should not delete.


EXTERNAL SERVICES

The app is one HTML file but it needs an internet connection for these:

- cdn.tailwindcss.com: styling. Without a connection the page will not look right. Your browser console may show a warning about using this in production. It is harmless.
- api.github.com: publishing and opening shared sets.
- api.dictionaryapi.dev: definition suggestions. The term you type is sent to this service.
- en.wikipedia.org: summary fallback for suggestions. The term you type is sent to this service.
- commons.wikimedia.org: the Find Image search. Your search text is sent to this service.

Images found through the image search keep their original licenses. Check the source page before publishing a set that uses them.


KEYBOARD SHORTCUTS

Flashcards
- Space, Up or Down arrow: flip the card.
- Right or Left arrow: next or previous card (in self-assess mode, know or don't know).

Learn
- Keys 1 to 6: choose an answer in multiple choice.
- Enter: continue after answering, or submit a written answer.

Dialogs
- Esc: close the open dialog.


LIMITS

- Image search covers Wikimedia Commons only, so it works best for concrete subjects such as animals, places and diagrams.
- Uploaded images are stored inside the set as image data, which uses browser storage quickly and makes a set too large to publish. Use image URLs or the image search for sets you plan to share.
- Dragging cards to reorder works with a mouse. On touch screens use the up and down buttons.
- Starred terms are saved locally and are not included in published sets.
- The page address does not change as you move between sections.


BROWSER SUPPORT

Any current version of Chrome, Edge, Firefox or Safari.


PROJECT STRUCTURE

index.html    The entire app: markup, styles and scripts.
