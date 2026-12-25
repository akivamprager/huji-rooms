# Working on this project (for any AI assistant)

Start here, then read `README.md` (files, data, privacy). This file holds what the code doesn't
show: the rules, the recurring work and what has already been decided. Keep it up to date: when one
of them changes, change it here in the same commit.

**What it is:** a small, unofficial Hebrew (right-to-left) site showing when rooms at Givat Ram and
Mount Scopus are occupied by lectures and recitations, and which rooms are free now, by building or
by walking distance. Live at https://huji-rooms.pages.dev/. Static files, no build step, no server,
free services only. Plain ES modules, no framework.

## Ground rules

- **Everything in this repo is public, and also served by the site** (including this file). No
  tokens, personal details or names. The site's address was chosen so that it doesn't show the
  maintainer's name: don't put the name, or a link to the repo, anywhere on the site.
- **Fully separate from the maintainer's semester tracker.** No shared code, no links between them.
- **Privacy is a promise to visitors** (README → Privacy, and the note on the page): no accounts,
  analytics, cookies, tracking or third-party requests; location is never sent or saved. The
  Content-Security-Policy in `index.html` enforces it. The contact form is only a link. If a feature
  would change any of this, ask first and update both texts.
- **Keep the disclaimer** (independent, unofficial, may be inaccurate).
- **Commit and push finished work yourself**, without asking each time; a push to `main` goes live
  within a minute or two (Cloudflare Pages). Run `git pull --ff-only` first: a bot commits new data almost daily.
  Use the repo's configured author and end the message with a `Co-Authored-By:` line naming the
  assistant. Never force-push without asking. If git or anything else is blocked, give the
  maintainer the exact command, one per code block, and continue from its output.
- Reply in the language of the question. The site's text is Hebrew.

## After any change

1. `npm test`.
2. **Bump `CACHE` in `sw.js`** when a file is added, removed or renamed, and list it in `SHELL`.
3. Look at it: `python3 -m http.server` → http://localhost:8000, phone and desktop width, both campuses.
   Check that chevrons and arrows point the right way in right-to-left.
4. After the push, check the live site.

## Data

- `tools/rooms.mjs` runs once a day in GitHub Actions (`data.yml`) and commits `data/` only if
  something changed. Once a day is the maintainer's choice; don't poll the Shnaton more often. Don't
  edit `data/` by hand.
- The academic year is the one the Shnaton marks as current, so a new year needs no change
  (`SHNATON_YEAR=2028` forces one).
- The script refuses to save when many requests fail or when a campus loses more than half of its
  entries, because the API sometimes answers with sessions missing. If the job fails for that
  reason, check the Shnaton by hand before using `FORCE=true`.
- The Shnaton is sometimes unreachable from GitHub although it works from Israel (the university seems to
  block servers abroad; since 12/2026). Run `node tools/rooms.mjs` on a computer in Israel and push the
  result. The daily job tries again for about an hour and only leaves a
  warning in its run; it fails, and GitHub emails the maintainer, when the data hasn't been updated for more
  than 3 days (`RETRY_MINUTES`, `MAX_AGE_DAYS` in `data.yml`). So a failure email needs attention.
- API quirks: no CORS, `courseIds` is limited to 200 characters per request, and Givat Ram is campus `1`
  ("אדמונד י' ספרא"), Mount Scopus `0`. In a sandbox with a proxy, Node needs `NODE_USE_ENV_PROXY=1`.
- No teacher names or emails are kept, although the API returns them.
- `buildings/` (names, aliases, locations) and `paths/` (walking network) are rebuilt only when the campus
  changes: `node tools/paths.mjs <gr|scopus>`.
- A new campus: add it to `campuses.js` and create its three files.
- GitHub turns off scheduled jobs after 60 days without repo activity. If `builtAt` in `data/*.json` is
  old, look at the Actions tab first.

## Decisions already made (don't reopen without a new reason)

- **Walking routes** use only the paths and roads of the university's campus maps, never lawns or
  hedges (only when no route is found, a lengthened straight line stands in for the distance). Roads
  are fine to walk on. Standing in or next to a building, its own rooms come first.
- **Closest room:** at a similar distance, prefer the one that stays free longer.
- **Choosing a building** immediately shows its free rooms and until when. With one favorite building, that is
  what opens. The last campus is remembered; the first time it's Givat Ram.
- **Search** ignores quote marks, knows building aliases and accepts Hebrew typed on an English keyboard.
- **No building photos** (tried and removed). The font is Heebo, like the Shnaton, self-hosted.
- **The icon** combines a search glass and a building. The install button is hidden inside the installed app.

## Open items (update as they close)

- The daily job has been blocked since 24.12.2026 (above). If it lasts, let a Mac in Israel do the refresh.
