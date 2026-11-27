# Limitations

The full list of what Recipes does not do, or does only in part, with what each point means in
practice. The short version is in the [README](../README.md#limitations).

## The platform

- It is a web app added to the Home Screen, not an App Store app. It opens full screen with its own
  icon, but it can do only what Safari lets a web page do.
- It was tried on two iPhones, the owner's with iOS 27. It has not been tried on Android, on an iPad,
  or as a Mac app added to the Dock; the wide layout was checked in a desktop browser only.
- The setup steps name buttons as they were on iOS 26 and 27 and on GitHub in November 2026. Apple and
  GitHub rename things, so some steps may not match what you see.
- Each device keeps its recipes in its own browser storage. On an iPhone the Home Screen app's storage
  is separate from Safari's, so the same address opened in a Safari tab shows an empty app.
- Removing the Home Screen icon removes everything on that device that was not synced. A device with no
  library keeps its recipes nowhere else, unless a backup file is saved.
- WebKit, Safari's engine, says a Home Screen web app keeps its own count of days of use and is not
  expected to lose its data for lack of use, and the app asks for its storage to be kept. WebKit can
  still clear stored data when a device runs short of space.
- After one visit with a connection it works offline. Syncing, saving from Safari, reading pictures and
  receiving new versions need a connection.

## Everyday use

- Search finds the words as typed, anywhere in a recipe. It does not allow for a spelling mistake or
  for another form of a word.
- There is no trash and no undo. A deleted or overwritten recipe can be brought back only by hand, from
  the library's history on GitHub, and only if that device had synced it.
- It was made for a home collection of tens of recipes. It has not been tried with hundreds or
  thousands.

## Hosting, accounts and keys

- The app's code has to be in a public repository, because GitHub Pages on the free plan serves only
  public repositories. The recipes are in a separate, private repository.
- The app has no accounts or sign-in of its own. Every person needs a GitHub account, and access to a
  library is a GitHub key entered on each device.
- Two people sharing one library need a GitHub organization to own it (free): a fine-grained key cannot
  reach a personal repository its owner was only invited to. The organization's default key rules
  (approval by an owner, and a lifetime of at most 366 days) have to be changed first.
- Keys are fine-grained personal access tokens, limited to the one library with Contents set to read and
  write. Each device keeps its key in its browser storage, and each Shortcut keeps a key as plain text
  inside it, so sharing a Shortcut shares its key.
- GitHub Pages serves every site of one account from the same address (`username.github.io`), and a
  browser keeps stored data by address. Any other site published from the same account or organization
  can therefore read this app's stored recipes and key in that browser. Publish the app from an account
  or organization that publishes nothing you do not trust.
- Recipes are not encrypted. Their privacy rests on the library repository being private, and on GitHub.
- Anyone who can write to a library can change its workflow file, and so use the Google key saved in it.
- Keys made with no expiry date stay valid until they are cancelled on GitHub. The key of a lost phone
  has to be cancelled by hand.
- Setting up a library is about 20 minutes on GitHub, and each further part (saving from Safari, reading
  pictures, Clock timers) adds a Shortcut made by hand or a setting on GitHub.

## Getting recipes in

- iOS gives a web app no place in the share sheet, so every way in from another app is a Shortcut made
  by hand: 9 steps for Safari, 12 for pictures, 5 for the Clock timer. The Safari one needs **Allow
  Running Scripts** turned on in the Shortcuts settings.
- Saving a page works from Safari, and from apps that show pages with Safari's own viewer. It does not
  work from other browsers.
- Saving from Safari works only on pages that carry recipe data (schema.org Recipe, as JSON-LD or the
  older microdata). A page with neither gives only its title and link, to be filled in by hand. Saved
  copies of one recipe page from each of 23 well-known sites were tried, and all but one carried the
  data; the one that used the older markup is now read too.
- Ingredient groups are worked out from the page's layout. They were right on saved copies of ten pages
  (three of them grouped) and on one live page from a phone; other layouts may lose their groups.
- Both Shortcuts appear in Safari's share sheet, because iOS offers a Shortcut that takes pictures for
  web pages too. Their names say which to use.
- There is no pasting a link inside the app and no bulk import of bookmarks, although the decisions
  list both for the first version.
- Each ingredient line is also split into amount, unit and item, roughly: "2 and 1/4 cups" is read as 2,
  and "150g/5oz" loses its unit. The line as written is always kept and shown, so this matters only to
  scaling and conversion, which are not built.
- Folders are chosen by hand. The decisions planned for Cuisine to fill in from imported recipes; that
  was not built, and a page's cuisine and category are not kept.
- The Safari Shortcut holds a copy of the script that reads the page. When the app's script improves,
  each Shortcut has to be updated by hand; the app says when.

## Reading pictures with AI

- It depends on Google's free tier and its terms, described in [architecture.md](architecture.md#reading-pictures): what is sent may be used by Google
  and read by its reviewers, the limits are not published, and Google can change or end the free tier
  or the model.
- The reader can misread. In tests a half written as one character (½) sometimes came back as 1/2, and
  a dash as a hyphen; cut-off or covered words are left as read and listed as unsure. Every recipe
  waits for review, but checking it is up to the person.
- Pictures that do not show the recipe's name give a suggested title, marked as such, or none.
- A reading takes a minute or two, most of it while GitHub starts the Action.
- Each reading uses the library's GitHub Actions allowance. Private repositories on the free plans
  include $12 of compute a month, about 2,000 minutes of a standard Linux runner; a reading takes about
  a minute.
- Up to 6 pictures can be sent from the app's own screen and 10 through the Shortcut, at most 8 MB a
  picture and 13 MB for all of one share.
- From a note, only the pictures are sent. Typed text reaches the reader only inside the extra picture
  of the whole note that Notes hands over.
- Sending pictures from the app's own + button has been run only on a computer, not on a phone.
- The pictures stay in the library with the recipe they became, so the library grows with each one.
  GitHub recommends keeping a repository under 10 GB, far more than a home collection reaches.
- The importer runs the latest code from the app repository the library was set up from, on GitHub's
  `ubuntu-latest` image with the Node.js that image provides (it needs version 20 or later).

## Syncing

- It is not live. A device sends a change a few seconds after it is made, and picks up others' changes
  when the app opens, when the list is pulled down, or when it comes back to it after an hour, so two
  phones can differ until both have synced.
- For each recipe the newer change wins. When two devices changed the same recipe since they last
  synced, the other version is saved in the library's `clashes/` folder, which the app does not show.
- If one device deletes a recipe and another edits it afterwards, before the deletion reached it, the
  recipe comes back.
- Some things stay on each device and are never synced: which headings are folded, ticked ingredients,
  the kitchen view's place and its running timers.

## The kitchen view and timers

- Keeping the screen awake uses a browser feature that Home Screen web apps have had since iOS 18.4. On
  an older iOS, or where the phone refuses, the screen dims as usual and the view says so.
- Ringing with the phone on silent uses a feature only Safari offers. In another browser the sound of a
  timer follows the device's own rules.
- Timers in the app ring only while Recipes is open on screen. With the phone locked or another app in
  front, they do not.
- Timers in the Clock app need the "Recipe Timer" Shortcut, made by hand. Coming back to Recipes by
  itself relies on a `webapp://` address that Apple does not document and could change; without it you
  come back by hand.
- The app cannot see or cancel a timer in the Clock app. It keeps its own count from the moment of the
  tap.
- Times are found by reading the words of a step ("10 minutes", "5 to 7 minutes"). Unusual wording may
  not give a timer button.

## Sending a recipe as a link

- The whole recipe is inside the link, after the `#`. Browsers do not send that part to any server, but
  anyone who has the link can read the recipe, and messaging apps may keep or preview it.
- Pictures, folders, the heart and the rating do not travel.
- On an iPhone the link opens in Safari, not in the Home Screen app. Keeping the recipe needs the Safari
  Shortcut, or a copy of the app with a library connected.
- A long recipe makes a long link. Past 6,000 characters the app warns that some apps may cut it short.
- It was tried by sending a recipe from one iPhone to itself through Messages, not yet between two
  people's phones.

## Not built

- A photo for each recipe: decided, but not built. Each recipe shows a colored tile with its first two
  letters.
- From the later list in [decisions.md](decisions.md): scaling servings, US and metric
  conversion, a shopping list, a pantry list, a fridge photo that proposes pantry changes, "what can I
  make", printing and exporting beyond the backup file, and a warning when a new recipe looks like one
  already saved.
- Pasting a link inside the app, and importing a bookmarks file.
- Never planned: nutrition, meal planning, sharing beyond a link or a shared library.

## The project itself

- It is one person's project, built in about two weeks with an AI assistant. There is no support, no
  promise of updates and no service behind it.
- It was tried on a small number of devices (two iPhones and desktop browsers) and recipe sites.
- There are no automated tests of the screens, no outside review of the code or its security, and no
  accessibility audit. The interface is in English only; the reader keeps a recipe's own language.
- It depends on free plans: GitHub Pages, GitHub Actions and Google's Gemini free tier. If one changes
  its terms or ends, the app, the reading of pictures, or both stop working. Recipes already in a library
  stay there as plain JSON files, one per recipe, readable without the app.
