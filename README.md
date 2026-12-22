# Spelling practice

A spelling practice web app for elementary students. Kids hear a word, hear it in a sentence, then type the spelling. Grown-ups add word lists, pick Dolch sight word lists, and choose practice or test mode. Everything is saved in the browser on each device.

Hosted with GitHub Pages. Open the site in Chrome or Safari and use "Add to Home Screen" to install it like an app.

When you change `index.html`, bump `VERSION` in `sw.js` so installed copies update.

## Shared word lists

`word-lists.txt` holds word lists that load on every device. Start a list with `# List name`, then one word per line, optionally followed by ` - ` and a sentence to read aloud. Lines starting with `//` are notes. Inside a list, a `## Week of Jan 5` line starts a new week: the whole list stays available, and the app also offers "List · This week" (the last week in the list) plus each earlier week under a fold, so students can focus on the newest words. The file is public, so keep names and scores out of it.

To add a list from inside the app, use **Share** on a list in the Grown-ups tab. With a fine-grained token (this repository only, Contents: Read and write) connected under "Share lists to GitHub", the app writes to `word-lists.txt` directly. Without one, it shows the text to paste. The token stays in that device's browser and is never included in backup codes.

## Grade-level spelling

`grade-words.txt` has a spelling list for each grade, Kindergarten through Grade 5, built around the patterns usually taught at that level. Same format as `word-lists.txt`. Name lists "Kindergarten ..." or "Grade N ..." so the app starts each student on the list for their grade.
