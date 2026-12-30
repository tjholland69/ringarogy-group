---
name: sync-obsidian
description: Resync the ringarogy.com project list from the Obsidian vault and ship it as a pull request. Previews what changed (projects added, removed, renamed or reordered), asks before writing, then branches, builds, commits app/projects.json and opens a PR. Use this whenever the user wants the site to reflect their Obsidian notes, e.g. "resync obsidian", "update the project list", "I added a project note", "is the site in sync with my vault", "pull my projects from Obsidian", or after they create, rename or hide a note under Projects/ in the vault, even if they don't say "sync".
---

# Sync the project list from Obsidian

The site's "Works in progress" list lives in `app/projects.json`. It is
generated from the user's local Obsidian vault by `scripts/sync-projects.mjs`
(`npm run sync`). The vault exists only on this Mac, so this sync can't run in
CI. A person (or this skill) has to run it and ship the result as a PR. Merging
to `main` deploys to ringarogy.com automatically, which is why the change goes
through a PR the user approves.

## How notes map to the site

The script reads every `.md` note under `<vault>/Projects/` (and one folder
down, e.g. `Projects/NDAZ/NDAZ.md`). The vault is `$OBSIDIAN_VAULT`, or by
default `~/Documents/Obsidian Vault`.

| Frontmatter | Effect |
|:--|:--|
| `type: project` | Required, or the note is ignored |
| `domain` | Required: the link, e.g. `ndaz.app` |
| `site_name` | Display name (falls back to `project`) |
| `site_order` | Sort position; unordered ones go last, alphabetically |
| `site_status` | Public line under the name, up to 80 characters (editable in Amazing Tim) |
| `site: false` | Keeps the project off the site |

## Workflow

### 1. Start from an up-to-date `main`

Run from the repo root (`~/IdeaProjects/ringarogy-group`):

```bash
git status --short
git fetch -q && git checkout main && git pull -q
```

If the working tree has uncommitted changes, stop and ask the user what to do
with them rather than carrying them onto the sync branch.

### 2. Preview

```bash
npm run sync -- --dry
```

Output lines: `+` added, `-` removed, `~` renamed or status changed, `Order changed.`, or
`Already in sync: N projects.`

- **Already in sync:** tell the user and stop. Nothing to ship.
- **`Skipped <file>` warnings:** a note has `type: project` but no name or
  domain, so it won't appear. Name the note and the missing key; the user
  may have meant it to show up.
- **`No Projects folder`:** the vault isn't where expected. Ask for the
  path and rerun with `OBSIDIAN_VAULT="<path>" npm run sync -- --dry`.

A `status:` line is public wording, so show it to the user exactly as written.

A `-` line removes a project from the live site, so call removals out plainly.
They are often a typo in the note's frontmatter rather than an intent to hide it.

### 3. Ask before writing

Show the preview and ask (AskUserQuestion) whether to ship it: "Open a PR"
or "Not now". Don't proceed without a yes.

### 4. Write, verify, open the PR

```bash
git checkout -b sync-obsidian-$(date +%Y-%m-%d)
npm run sync
npm run lint && npm run build
```

If a branch with that name exists, add a suffix (`-2`). After the build,
check that each project name from `app/projects.json` appears in
`out/index.html`; that confirms the page really renders the new list.

Commit only `app/projects.json`. Other changed files are not part of this
sync. Use a message that lists the changes, e.g.:

```
Sync project list from Obsidian

+ Parallel Cals (https://parallel-cals.com)
- NDAZ (https://ndaz.app)
```

End it with the commit attribution lines this session uses. Then:

```bash
git push -u origin HEAD
gh pr create --base main --title "Sync project list from Obsidian" \
  --body "<the change lines, plus: checked lint, build, rendered page>"
```

### 5. Report

Give the PR link and the change list. Say that merging deploys to
ringarogy.com within about a minute. Leave merging to the user unless they
ask you to merge; the merge is what publishes the change.

## Notes

- Don't edit `app/projects.json` by hand. Fix the note in Obsidian and
  resync, or the next sync will undo the edit.
- `npm run dev` also runs the sync first (`predev`), so a local dev session
  can leave `app/projects.json` modified. If `git status` shows that on
  `main`, this skill is the way to ship it.
