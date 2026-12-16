# Cubicle Claus

Twelve days of Christmas in one open-plan office: a small browser game with a working Secret Santa draw. Each day has a mini-game, an office meme and a real safety tip.

It is one static file, `index.html`. There is nothing to install or build, and it makes no network requests.

## Put it online with GitHub Pages

1. Create a new repository and upload `index.html`, `README.md` and `FONT-LICENSE.txt`.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

On a free GitHub account, Pages needs a public repository. The published site is public either way.

## Run the Secret Santa

1. Open the **published** site (links made from a local copy won't work for other people).
2. Click **Mailroom**, add names, and optionally list pairs to keep apart, a budget and a date.
3. Choose whether all 12 days open at once or one opens per day.
4. Click **Draw names**, then send each person their own link.

The draw is saved in the organiser's browser, so you can come back and copy a link again. Clearing browser data removes it.

### Privacy

Names are never uploaded or added to the repository. They live in the organiser's browser and inside the links. The links are encoded, **not encrypted**: anyone holding a link can see that one match. Use first names, and don't put anything sensitive in the budget or date boxes.

## Change things

Everything is near the top of the script in `index.html`:

- `CONFIG.UNLOCK_FROM`: set a first day, such as `"2026-12-14"`, to open one window a day for visitors without a Secret Santa link
- `CAST`: names, roles, abilities, weaknesses and gift ideas
- `DAYS`: titles, memes and safety tips

## Credits

Characters, art, jokes and games are original to this project. The font is [Archivo](https://github.com/Omnibus-Type/Archivo), used under the SIL Open Font License (see `FONT-LICENSE.txt`).
