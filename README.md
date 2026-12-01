# Corgi · Accounts for Herdr

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi Accounts: the All · Blue · Red chips over the sidebar; in front, Blue shows only its two spaces and agents" /></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.16+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

Accounts adds one switch that picks which account Herdr shows. You describe your accounts once (a client, a side project, two Claude
subscriptions) and say which folders and git remotes belong to which. The mod draws a small "All · Blue · Red" block,
works out which account each space belongs to, and tells the other Corgi mods: Go to, the chat bar, Worktrees and PR
review then show the account in view, tag the rest, and start agents with that account's Claude config.

The screenshots on this page show the app in a test window with invented accounts ("Blue", "Red") and invented
projects.

## What it does

### Switch between accounts

Click a chip to show every account (All) or only one.

![Two windows side by side: All shows four spaces and four agents; Blue shows two of each and a dot on Red](docs/screenshots/views.webp)

- The view is shared state (`accounts.view`). Every mod that reads it follows at once; the sidebar lists follow
  through a small clone (see [Filter Herdr's own lists](#filter-herdrs-own-lists)).
- Switching away from the space you are in takes you back to where you last were in that view.
- An account you can't see that has an agent waiting for you turns its chip red, with a dot.

### Assign spaces to accounts

**Why is this space in Red?** Right-click the block for the list of spaces and their accounts.

![The space list: four spaces, each with Blue, Red and Auto; web-shop is pinned to Red](docs/screenshots/space-list.webp)

- A space's account is the first rule that matches its folder or its git remote, else the view it was created in,
  else the default.
- Click an account to pin a space to it; Auto (or a right-click on the row) drops the pin and the rules decide again.
- A new space belongs to the view it was made in, from its first frame.

### Chat bar bubbles per account

The [chat bar](https://github.com/saefty/herdr-corgi-chatbar) tags each bubble with its account and dims the ones
the view hides.

![Blue in view: the web-shop bubble tagged Blue in front, the garden-planner bubble tagged Red dimmed](docs/screenshots/chatbar.webp)

- Go to from a bubble of a hidden account switches the view first, then goes there.
- A new agent from Go to starts with its account's Claude config (`CLAUDE_CONFIG_DIR`).

### Worktrees per account

**What did I leave unpushed in this account?** [Worktrees](https://github.com/saefty/herdr-corgi-worktrees) lists
only the checkouts of the account in view.

![Red in view: Worktrees lists garden-planner and recipe-box, the two Red repos, both never pushed](docs/screenshots/worktrees.webp)

- A checkout's account comes from the same folder and remote rules.
- With All in view, every checkout shows.

## Works with

On its own, Accounts shows only its chips. It keeps your accounts in one place, and the other Corgi mods read what
it publishes. Each of them keeps working without it.

- **[Go to](https://github.com/saefty/herdr-corgi-goto)** tags results with their account, prefers the account in
  view when a name is ambiguous, switches the view before it goes somewhere hidden, and starts agents with the
  account's environment.
- **[Chat bar](https://github.com/saefty/herdr-corgi-chatbar)** tags bubbles and dims the ones the view hides.
- **[Worktrees](https://github.com/saefty/herdr-corgi-worktrees)** lists only the view's checkouts.
- **[PR review](https://github.com/saefty/herdr-corgi-pr-review)** shows the pull requests of the account in view,
  runs Claude, `gh` and clones with the environment of the pull request's account, clones into the account's
  `cloneRoot`, and offers "Switch to Red" for a pull request the view hides.

## Requirements

- herdr-app 0.1.16 or newer.
- `git` for remote rules (`git remote get-url origin`, once per folder). Nothing else; no network, no model calls.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable accounts</code>. By hand: copy <code>mods/accounts</code> to <code>~/.config/herdr-app/mods/</code>.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Describe your accounts</b><br /><sub>Write <code>~/.config/herdr-app/accounts.config.json</code> (see <a href="#settings">Settings</a>).</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Place the block</b><br /><sub>Add it to a layout of yours (below). It docks nowhere by itself.</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-accounts/tree/main`

The block must be in the layout you use: its commands and the requests from Go to and the chat bar reach only a copy
that is shown. In a copy of Herdr's main layout (`herdr-app do layout.clone '{"name":"main","as":"mine"}'`), put it
at the top of the sidebar, under the brand block:

```json
{ "id": "accounts", "type": "block", "content": { "mod": "accounts" }, "size": { "px": 34 } }
```

or float it over any node:

```json
"floating": [ { "id": "accounts", "content": { "mod": "accounts" }, "edge": "top", "align": "center" } ]
```

Then run `herdr-app check ~/.config/herdr-app/mods/accounts`.

## Settings

`~/.config/herdr-app/accounts.config.json`. Every key is optional; without `contexts` the block says "No accounts set
up" and the mod publishes nothing. The file is read again every 5 seconds, so edits apply without a reload.

```json
{
  "default": "blue",
  "contexts": {
    "blue": { "label": "Blue", "color": "ansi4", "claudeConfigDir": null, "cloneRoot": "~/code" },
    "red": { "label": "Red", "color": "ansi5", "claudeConfigDir": "~/.claude-red", "cloneRoot": "~/code/red" }
  },
  "rules": [
    { "path": "~/code/red", "context": "red" },
    { "remote": "github\\.com[:/]red-org/", "context": "red" }
  ]
}
```

| Key | Meaning | Default |
|---|---|---|
| `contexts` | Your accounts by id, in chip order. `all` is reserved. | none |
| `contexts.<id>.label` | The chip and tag text. | the id |
| `contexts.<id>.color` | A theme color name (`ansi4`, `accent`) or `#hex`. | `ansi4`, `ansi5`, `ansi2`, … in order |
| `contexts.<id>.claudeConfigDir` | `CLAUDE_CONFIG_DIR` for agents started in this account; `null` unsets it (Claude's default `~/.claude`). | `null` |
| `contexts.<id>.cloneRoot` | Where PR review clones this account's repos. | none |
| `default` | The account of a space nothing else matches. | the first context |
| `rules` | `{path, context}` matches the folder and everything under it (case-insensitive, `~` is your home); `{remote, context}` is a case-insensitive regex on the folder's `origin` URL. The first match wins. | none |

Pins you make in the space list are kept in `~/.config/herdr-app/data/accounts/spaces.json`.

## Commands

| Command | What it does |
|---|---|
| `accounts.next` | All, then each account in order, then All again. |
| `accounts.set:<id>` | Show one account; `accounts.set:all` shows everything. |
| `accounts.spaces` | Open the space list (as a right-click on the block). |
| `accounts.pin:<id>` | Pin the shown space to an account; `accounts.pin:auto` drops the pin. |

Bind them in `keys.json`, for example `"ctrl-alt-a": "accounts.next"`. The repo has no sample `keys.json`, so it binds
no key for you.

## What it publishes

Other mods read these through Herdr's shared state; the shapes and the versioning are in
[PROVIDERS.md](mods/accounts/PROVIDERS.md).

| Key | For |
|---|---|
| `goto.context` | Go to, the chat bar, Worktrees, timetrack: account per space, folder and remote rules, labels, colors, env, the account in view (`current`, `null` for All), and where to send requests. |
| `pr-review.contexts` | PR review: the same accounts with clone folders, and `show`/`reveal` on `accounts.view`. |
| `accounts.view` | `"all"` or an account id. |
| `accounts.api` | `{version: 1}`. |

It takes requests on `accounts.request`: `{context, run, at}` from Go to and the chat bar (switch the view when it
hides `context`, then run the commands), and `{action: "assign", space, context, at}` (pin; `context: null` unpins).

## Filter Herdr's own lists

Herdr's own Spaces, Agents and Tabs lists don't know about accounts: Herdr has no API yet for a mod to narrow them
([herdrdev/herdr-app#1666](https://github.com/herdrdev/herdr-app/issues/1666)). Until it has, you filter them with a
clone of each list (`herdr-app do mod.clone '{"name":"spaces","as":"spaces-accounts"}'`) and a few marked lines that
read `goto.context.current`, and you point your layout at the clones. This repo publishes no clones: they would go
stale with every Herdr update. [RECIPE.md](RECIPE.md#filtering-herdrs-own-lists-clones) has the exact lines, how to
start agents with the account's environment from the + menu, and the steps to redo the clones after a Herdr update.
An agent can do it for you; it asks before it changes anything in `~/.config/herdr-app`.

When Herdr adds that API, Accounts will use it and you can remove the clones.

## Limits

- Spaces on other machines get their account from a pin or the view they were made in; rules are checked for local
  spaces only.
- Go to and Worktrees pick the longest matching folder rule, accounts the first. Keep path rules from the most to the
  least specific and they agree.
- Without the filtering clones, Herdr's own Spaces, Agents and Tabs lists show every account.
- The view applies to the whole window. Layouts can't have their own view.

## Files

- `mods/accounts/`: the mod. `rules.js` (the account of each space), `config.js` (the settings and their defaults),
  `doc.js` (what is published), `main.js` (the block, the space list, requests and commands).
- `mods/accounts/PROVIDERS.md`: the contract for other mods.
- `RECIPE.md`: the brief to build it from scratch, the behavior to preserve, and the clone recipe.

## Tests

`python3 .github/scripts/check.py` runs the unit tests (`node --test` on `test_rules.mjs` and `test_doc.mjs`), a
syntax check and the leak scan, as CI does.

## License

MIT
