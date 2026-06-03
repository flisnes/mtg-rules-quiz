# The Stack — MTG Rules Trainer

A single-page quiz app for learning Magic: The Gathering rules, the stack, priority, layers, state-based actions, and other interactions.

Live at: _add your GitHub Pages URL here once deployed_

## Features

- ~25 questions across the stack, layers, SBAs, replacement effects, combat, priority/timing, triggered & activated abilities, hexproof/protection, and more
- Category filters with per-category best scores (saved in `localStorage`)
- Answer options shuffled per question
- "Review missed" mode at the end of each round
- Card art fetched from [Scryfall](https://scryfall.com/docs/api) and cached locally
- Visual stack rendering for questions that involve multiple spells on the stack
- Works offline after first load (card art degrades gracefully to text placeholders)
- No build step — a single `index.html`

## Run locally

Open `index.html` in a browser. That's it.

(If your browser blocks `fetch` from `file://` for some setups, serve the folder with any static server, e.g. `python -m http.server`.)

## Adding questions

Edit the `QUESTIONS` array near the top of the `<script>` block in `index.html`. Each entry supports:

| field        | required | description |
|--------------|----------|-------------|
| `category`   | yes      | groups questions and adds a filter button |
| `difficulty` | yes      | `"Basic" \| "Intermediate" \| "Advanced"` |
| `color`      | yes      | `"W" \| "U" \| "B" \| "R" \| "G" \| "Multi" \| "C"` (badge flavor) |
| `q`          | yes      | the question text |
| `options`    | yes      | array of answer strings (rendered shuffled) |
| `answer`     | yes      | index of the correct option in the **original** `options` array |
| `explain`    | yes      | shown after the user answers |
| `scenario`   | no       | board-state setup, rendered in an italic callout |
| `cards`      | no       | array of card names, shown as inline thumbnails |
| `stack`      | no       | array of card names rendered as a stack visualization, **top to bottom** (`stack[0]` resolves first) |
| `ref`        | no       | rule citation, e.g. `"CR 405.5"` |

Card names must match Scryfall's exact name lookup. Verify by visiting `https://scryfall.com/search?q=!"Card Name"`.

## Deploying to GitHub Pages

1. Create a new GitHub repo (public).
2. Push this folder to the `main` branch.
3. Repo Settings → **Pages** → **Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait ~30 seconds, then visit `https://<your-username>.github.io/<repo-name>/`.

## Credits

- Card images and data from [Scryfall](https://scryfall.com).
- Card names, rules, and all related IP © Wizards of the Coast. This is an unofficial fan project, not affiliated with Wizards of the Coast.
