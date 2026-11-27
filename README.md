# Recipes

Recipes is a free recipe app for the iPhone that also opens in a browser on a computer. It does many
of the things paid recipe apps do: it saves a recipe from a web page, or from screenshots and photos,
without retyping it; files it in folders; syncs it between devices and the people of a household; and
has a kitchen view with timers for cooking. Pictures are read by an AI service. Web pages are read
from the recipe data they already carry, with no AI. Either way, a recipe waits to be checked before
it is kept.

It runs on free services only. The app is a web page served by GitHub Pages and added to the Home
Screen. Each household's recipes are in a private GitHub repository of their own, called a library.
Pictures are read by Google's Gemini on its free tier.

It was built by one person with an AI coding assistant, Anthropic's Claude: see
[How it was made](#how-it-was-made).

- **Add a recipe three ways:** type it in, save it from a web page with Safari's share sheet, or send
  screenshots and photos, which an AI service reads. Whatever arrives waits under To review to be checked.
- **Grouped folders:** main ingredient, dish, meal, cuisine and your own lists. A recipe can sit in
  several.
- **Search** across titles, ingredients, steps and notes.
- **The recipe page:** an Ingredients / Steps / Notes switch, tick-off circles, and headings such as
  "For the sauce" that fold away.
- **Syncing** between devices through a private GitHub repository, which a household can share. A
  single recipe can also be sent to anyone as a link.
- **A kitchen view** with every step in large type and the screen kept awake. Times in the steps
  become timers that run in the app or are handed to the iPhone's Clock app.

**Try the demo:** https://recipes-demo.github.io/recipes/ in any browser. On an iPhone, open it in
Safari and add it to the Home Screen (the three dots, **Share**, **Add to Home Screen**). Tap **Add
three examples** to look around. With no setup you can type, file and search recipes, cook from the
kitchen view with timers in the app, and send a recipe as a link. What you type stays in your own
browser. Syncing, saving from Safari and reading pictures need a library of your own: see
[Get your own copy](#get-your-own-copy).

<table>
  <tr>
    <td><img src="docs/images/list.png" width="190" alt="The list of recipes, with search and folder filters"></td>
    <td><img src="docs/images/recipe.png" width="190" alt="A recipe page with tick-off circles for the ingredients"></td>
    <td><img src="docs/images/kitchen.png" width="190" alt="The kitchen view, with one step lit and a timer running"></td>
    <td><img src="docs/images/recipe-dark.png" width="190" alt="The same recipe's steps in dark appearance"></td>
  </tr>
  <tr>
    <td>The list</td>
    <td>A recipe</td>
    <td>The kitchen view, timer running</td>
    <td>Dark appearance</td>
  </tr>
</table>

The screenshots show the three made-up example recipes the app comes with.

**Cooking from the kitchen view.** A step's time becomes a timer in the iPhone's Clock app, the app
comes back by itself, and ingredients are ticked off along the way:

<p align="center">
<img src="docs/images/kitchen-view.gif" width="300" alt="A screen recording of the kitchen view: moving through the steps, starting a five minute timer that appears at the top of the iPhone's screen, and ticking off two ingredients">
</p>

The clip was recorded on the owner's iPhone and shows a recipe from the owner's own library, saved
from the site it names.

## Limitations

- **Free plans only.** Pictures are read on Google's free AI tier, whose limits are not published and
  whose inputs Google may use.
- **GitHub's free plan** gives a private library about 2,000 minutes a month of the automation that
  reads pictures.
- **Built for a household, not to scale:** tens of recipes and a few people.
- **Technical setup:** a GitHub account, access keys, and Shortcuts put together by hand on each iPhone.
- **No pantry logic and no recipe suggestions.**
- **No shopping list, scaling, unit conversion or photo for each recipe.**
- **Made for the iPhone and Safari.** Not tried on Android.
- **The AI can misread,** so every recipe is checked before it is kept.
- **Timers in the app ring only while it is open.**
- **A web app, not an App Store app,** with no support behind it.

The full list, with what each point means in practice, is in [docs/limitations.md](docs/limitations.md).

## How it uses AI

- **Only pictures are read by AI.** Web pages are read from the recipe data they already carry, by
  code in this repository.
- **Pictures go to Google's Gemini,** made smaller first, from an automation (a GitHub Action) inside
  the private library. The app itself never calls Google.
- **The key stays in the library** as a secret. It is never on a phone and never in this repository.
- **The instruction is to copy, not to invent.** What the pictures do not show stays empty, and lines
  the reader was unsure of are pointed out.
- **Nothing is kept unchecked.** Each recipe waits under To review, with its pictures beside it.
- **The free tier's terms:** Google may use what is sent to improve its products, and its reviewers
  may read it, so send recipes and nothing private.

The longer account is in [docs/architecture.md](docs/architecture.md#reading-pictures).

## Get your own copy

1. Sign in to GitHub. On this repository's page, click **Use this template**, then **Create a new
   repository**. If that button is not there, click **Fork**.
2. Keep it **Public**, which GitHub Pages on the free plan needs, and name it `recipes`, which the
   publish script expects.
3. In your copy: **Settings**, then **Pages**, and deploy from the branch **main**, folder **/ (root)**.
   About a minute later the app is at `https://YOUR-USERNAME.github.io/recipes/`.
4. Add it to your iPhone's Home Screen, then follow [docs/setup.md](docs/setup.md) for the library,
   the Shortcuts and reading pictures.

Your copy is separate from this one: its recipes, keys and changes are yours alone. That matters most
for reading pictures, because a library runs the reader from the app repository it was set up from,
with that library's Google key.

## Try it on your own computer

Download this repository (the green **Code** button, then **Download ZIP**, or `git clone`), and in
its folder run:

```bash
scripts/serve.sh
```

Then open http://localhost:8787. Make the window narrower than 900 pixels to see the phone layout.
Nothing needs installing: the script uses the `python3` that comes with macOS developer tools.

## Run the tests

```bash
node --test tests/*.test.js
```

The 258 tests cover the data rules, the kitchen view's rules, merging two copies of a library, syncing
against a stand-in for GitHub kept in memory, reading the recipe data in a web page, the script the
Safari Shortcut runs, sending a recipe as a link, and pictures on their way to becoming recipes,
including the importer. They need Node.js 20 or later and git, and nothing else. The app itself does
not need Node.

To try syncing and the importer in a browser without touching GitHub, run
`node scripts/dev-server.mjs` and follow the lines at the top of that file.

To try the AI reader on pictures of your own, put a Gemini key in a file called `.env` in this
folder, as one line `GEMINI_API_KEY=...`, and run:

```bash
node scripts/try-reader.mjs picture1.jpg picture2.jpg
```

## Publish a change

```bash
scripts/publish.sh "What changed"
```

That records your changes, brings in anything published from another computer, runs the tests, stamps
a new version and sends it to GitHub. GitHub Pages shows it about a minute later. Each publish leaves
two entries in the history: your change, then a `Version ...` stamp. The script asks for your GitHub
key each time and saves nothing. The one-time setup is in [docs/setup.md](docs/setup.md).

## Work on it from another Mac

Everything needed is in this repository, so any Mac with git can take over:

```bash
git clone https://github.com/YOUR-USERNAME/recipes.git ~/Documents/Recipes
```

```bash
cd ~/Documents/Recipes && scripts/publish.sh --setup YOUR-USERNAME
```

After that, `scripts/serve.sh`, the tests and `scripts/publish.sh` work the same way there. When you
switch computers, publish from the one you are leaving first; the script then brings those changes in
on the other. If both changed the same lines it stops and says which files, without publishing.

## What is where

| Path | What it holds |
| --- | --- |
| `index.html` | The page that loads everything |
| `css/app.css` | All styling. Light and dark differ only in the color tokens at the top |
| `js/model.js` | Data rules with no screen or storage in them: recipes, ingredient lines, headings, timers, search, folders |
| `js/store.js` | The library on this device, kept in the browser's IndexedDB, with the pictures still waiting to be sent, which groups are folded away on each recipe's page here, and what the kitchen view remembers: the step each recipe was left at and the timers that are running |
| `js/kitchen.js` | The kitchen view's rules with no screen in them: which steps show and in what order, what a timer has left, the link that starts one in the Clock app, the address that brings the app back afterwards, and what is worth keeping of what a device remembers |
| `js/share.js` | Sending a recipe as a link: what travels, how it is packed into the link and unpacked, and the recipe data the page that shows it carries |
| `js/jobs.js` | The rules for a picture job, shared by the app and the importer: its file and folder names, what its file holds, how small a picture is made, the file a Shortcut shares whole with its pictures inside it, and the workflow file a library needs |
| `js/sync/` | Syncing: `github.js` (the few GitHub calls), `merge.js` (how two copies become one), `sync.js` (one round, including pages waiting in the inbox and pictures on their way to being read), `auto.js` (when to sync), `originals.js` (fetching the pictures a recipe was read from, and keeping them on the device) |
| `js/import/` | Reading recipes that come from outside. `page.js` turns the recipe data a web page carries into a recipe waiting for review; syncing uses it for pages in the inbox |
| `shortcuts/` | `save-page.js`, the script the "Save Webpage to Recipes" Shortcut runs on the page open in Safari |
| `importer/` | What a library runs when pictures arrive, in Node with no packages: `run.mjs` (the command), `jobs.mjs` (works through the waiting jobs), `unpack.mjs` (finds the pictures in a file that was shared whole), `reading.mjs` (from what was read to a recipe), `git.mjs` (the commit), and `readers/` (the AI reader, `gemini.mjs`, and a stand-in). It uses `js/model.js`, `js/jobs.js`, `js/import/page.js` and `js/sync/merge.js`, so those must stay free of anything only a browser has. The app never loads it |
| `js/ui/` | The screens: `home.js` (list, filters, sidebar, To review), `recipe.js`, `editor.js`, `review.js` (keep or discard a recipe that arrived), `photos.js` (choosing pictures to send), `send.js` (the steps for the Send Notes/Photos to Recipes Shortcut), `pictures.js` (showing the pictures a recipe was read from), `save.js` (the steps for making the Shortcut and for updating its script), `read.js` (the steps for setting a library up to read pictures), `kitchen.js` (the kitchen view), `timers.js` (the running timers, the alert at zero and its sound), `clock.js` (the steps for the Recipe Timer Shortcut), `sent.js` (making the link for a recipe, and the page that shows one that was sent), `settings.js`, `state.js` (what is on screen now, and the ticked ingredients), and helpers in `dom.js` |
| `js/sample.js` | Three made-up example recipes |
| `sw.template.js` | The worker that keeps a copy of the app for offline use. Edit this one |
| `sw.js`, `js/version.js` | Generated from the template by `scripts/publish.sh` on every publish. Never edit by hand |
| `manifest.webmanifest`, `icons/` | Name and icon for the Home Screen and Dock |
| `proofs/` | The test page the Clock timer was first tried with on a real phone. The app's own screen for it is Settings, Timers |
| `tests/` | Tests for the data rules, the kitchen view's rules, merging, syncing, the inbox, the web-page reader, the page script, picture jobs, the importer and sending a recipe as a link, plus `fake-github.js`, the stand-in they sync against |
| `scripts/` | `serve.sh` to run it locally, `publish.sh` to publish, `dev-server.mjs` to try syncing and the importer locally, `try-reader.mjs` to try the AI reader on pictures |
| `docs/` | [setup.md](docs/setup.md) (every step that needs a sign-in on GitHub or a phone), [architecture.md](docs/architecture.md) (how it works, and what was tried), [decisions.md](docs/decisions.md) (what the owner chose, and why), [limitations.md](docs/limitations.md) (the full list), and in `images/` the screenshots this page shows |
| `LICENSE` | The MIT license the code is published under |

## Keeping private things private

This repository is public, so three things must never be committed: `.env` (the AI key),
`samples/` (personal screenshots used for testing), and any GitHub key. The first two are listed in
`.gitignore`, and `scripts/publish.sh` refuses to publish if either is tracked.

## How it was made

The code, the tests and the documentation in this repository were written by an AI coding assistant,
Anthropic's Claude, working in Claude Code, in conversation with the owner in November 2026. The owner
set the goals, made the design choices recorded in [docs/decisions.md](docs/decisions.md) from options
the assistant laid out, published every change themselves, and tried it on their own iPhone as each
part was built, reporting what did not work. The assistant made the changes and the fixes, and ran the
real AI reader on made-up pictures and on the owner's own screenshots, which are not in this repository.

What was checked:

- The unit tests under [Run the tests](#run-the-tests).
- Every screen, by the assistant, in a desktop browser at phone width and in a wide window, in light
  and dark.
- Most of the app, by the owner, on an iPhone.

What was not done: automated tests of the screens, a review of the code or its security by anyone
outside the project, and an accessibility audit.

## What was tried

What was tried, and on what, is recorded in the table at the end of
[docs/architecture.md](docs/architecture.md#things-proven-or-still-to-prove): what was proven on a real
iPhone, what was only checked in a desktop browser, and what has not been tried on a phone at all.

## License

MIT. See [LICENSE](LICENSE).
