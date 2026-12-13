# Spelling practice

A spelling practice web app for elementary students. Kids hear a word, hear it in a sentence, then type the spelling. Grown-ups add word lists, pick Dolch sight word lists, and choose practice or test mode. Everything is saved in the browser on each device.

Hosted with GitHub Pages. Open the site in Chrome or Safari and use "Add to Home Screen" to install it like an app.

When you change `index.html`, bump `VERSION` in `sw.js` so installed copies update.

## Shared word lists

`word-lists.txt` holds word lists that load on every device. Start a list with `# List name`, then one word per line, optionally followed by ` - ` and a sentence to read aloud. Lines starting with `//` are notes. The file is public, so keep names and scores out of it.
