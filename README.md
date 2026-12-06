# StudyBuddy

Open `index.html` through GitHub Pages (or any web server).

## Adding a unit
1. Put the unit's JSON file in `units/`, e.g. `units/genetics.json`.
2. Add an entry to `units/index.json`:
   ```json
   [{"id": "genetics", "title": "Genetics", "desc": "Unit 06 - Meiosis and Genetics"}]
   ```
   `id` must match the file name (letters, numbers, spaces, dashes, underscores).

## Sharing
- Students see a **Pick a unit** button for each entry on the start screen.
- Or send a direct link: `https://YOUR-USERNAME.github.io/YOUR-REPO/?unit=genetics`

Student progress is saved only in their own browser.
