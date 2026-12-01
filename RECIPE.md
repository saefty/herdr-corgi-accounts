# Corgi · Accounts

People who work for more than one client, or keep a side project next to their job, run several Claude accounts and
several sets of repos in one Herdr. This mod is the one place that says which space belongs to which account
("context"), lets the person choose which one is on screen, and tells the other Corgi mods through shared state. It
filters nothing itself: Go to, the chat bar, Worktrees and PR review read what it publishes.

![The chips and a filtered sidebar](docs/screenshots/views.webp)

**What you see:**
- A block (`mod.json`: `"place": "none"`, title "Accounts") placed by the person's layout, usually 34 px high at the
  top of the sidebar. A rounded (8 px) `surface` pill, 2 px padding and gap, horizontal (vertical when `placement()`
  says so). Chips, 22 px high, 8 px side padding, 6 px corners, 12 px text: "All", then one per context in config
  order with a 7 px round dot in the context's color before the label. The chip in view has `selected` background and
  `foreground` text, the others `surface` and `muted` (hover: `foreground`). Tooltips: "Show the spaces and agents of
  every account." / "Show only <label>."
- A chip of a hidden context with a `blocked` agent: text `blocked`, plus a 6 px `blocked` dot after the label,
  tooltip "An agent here is waiting for you.". Not with All in view, not on the chip in view.
- Without contexts: one `dim` line "No accounts set up", tooltip "Add contexts to accounts.config.json in Herdr's app
  home.".
- Right-click on the block (or `accounts.spaces`): a popup (`openOverlay` kind `popup`, 320 wide, 64 + 34 per space
  high, at most 420) with the props `{list: true}`. `popover` background, 6 px padding. A `dim` 11.5 px heading
  "Which account each space belongs to", then one 30 px row per space: the name (13 px, truncated), a chip per
  context (selected = the space's effective context) and "Auto" (selected while the space has no pin). Click a context
  chip: pin. Click Auto or right-click the row: unpin.
- A broken config: one `error` notification "Accounts: config not read" with the JSON error, once per distinct error;
  the mod keeps the defaults (no contexts) until the file parses.

**How it decides:**
- Config `<app home>/accounts.config.json`, read every 5 s (`config.js`: `normalize`). Contexts keep their order; the
  id `all` is reserved; label defaults to the id, color to `ansi4, ansi5, ansi2, ansi3, ansi6, ansi1` by position;
  rules for unknown contexts are dropped; `default` must be a known id, else the first context.
- A space's context (`rules.js`): pin > rule > created-in view > default. A rule is checked on the space's folder (the
  home folder when it has none) and its `git remote get-url origin` (once per folder per session). Path rules are
  case-insensitive prefixes that stop at `/` (`~/code` does not match `~/codex`); remote rules are case-insensitive
  regexes, a broken one matches nothing. First match wins.
- New spaces: a space id first seen after its machine's layout was `ready` is new (`madeNow`). With a context in view
  it is tagged `created: <view>`. Spaces present at start or when a machine connects are not new.
- Pins and created tags live in `<app home>/data/accounts/spaces.json` (`{manual, created}`), written with
  `writeTextFile(path, text, expected)`.
- Spaces on other machines: pins and created tags only (no git there).

**What it publishes** (`doc.js`, PROVIDERS.md): `goto.context` and `pr-review.contexts` from one function, so they
agree; `accounts.view`; `accounts.api {version: 1}`. Every write compares first. Empty config: both documents are set
to `null` only when they are its own.

**Switching** (`setView`): remember the active space under the old view (`localStorage` "lastPerView"), set
`accounts.view`, publish. If the active space is still visible, stay. Else select the remembered space of the new view
if it is still in it, else its first space.

**Requests** on `accounts.request`, taken in `render` once (`at` newer than the last, and not older than 5 s at the
first render), handled in `cx.timer.after(0)`, key set back to `null`:
- `{context, run, at}`: `viewFor(context, view, run has space.new, ids)`: switch when the view hides `context`, or when
  `run` makes a new space and the view isn't `context` (the new space must be tagged right). Then `run` in order.
- `{action: "assign", space, context}`: pin or unpin.

**Commands** (`nextCommand()`, a string): `next`, `set:<id|all>`, `spaces`, `pin:<id|auto>` (the active space).

## Watch out

- `herdr-app check` runs `init()`: return before any timer, `git` call or file write when `checking()` is true.
- The space list popup is a second copy of the mod with other props: it has its own instance and its own
  `localStorage`. It must not keep state the block needs; it sends `assign` requests and reads `goto.context`.
- Mod commands and requests reach shown copies only. A layout without the block gets no view switch from Go to.
- `nextCommand()` gives `set:red` for `accounts.set:red`: split on the first `:`.
- Shared state outlives a restart, so a request still in `accounts.request` from last session must not run again.
- The block may render before the first `resolve()`: draw from the config and the last state, never block on git.
- In a clone (below), never end an inserted expression with a `//` comment in the middle of a line: everything after
  it on that line is gone. Use `/* accounts: … */` inline.

## Behavior to preserve

These must still work after any change. Go to, the chat bar, Worktrees and PR review depend on them.

- Without `contexts` in the config, the mod writes neither `goto.context` nor `pr-review.contexts`, and clears them
  only when they are its own.
- `goto.context` and `pr-review.contexts` agree for every space id, label, color and env, and come from one config.
- `goto.context.current` is `null` exactly when the view is All (or an id the config no longer has).
- `goto.context.request` is `"accounts.request"`; `pr-review.contexts` contexts `show` on `accounts.view` with values
  `["all", id]` and `reveal` that id.
- `env.CLAUDE_CONFIG_DIR` is an absolute path, or `null` to unset it.
- First matching rule wins; path rules stop at `/`; a broken regex matches nothing; pin > rule > created > default.
- A space made while a context is in view belongs to that context unless a rule or pin says otherwise.
- A request from Go to with `space.new` switches to the target context first, so the new space is tagged right.
- A request is taken once and the key set back to `null`; a request left over from before the start is dropped.
- Switching back to a view returns to the space last used there.
- A hidden context with a blocked agent shows the red chip and dot.
- `accounts.next`, `accounts.set:<id|all>`, `accounts.spaces`, `accounts.pin:<id|auto>` keep working.
- Every shared write compares first (a write re-renders every mod).

**Done when:** `python3 .github/scripts/check.py` passes; `herdr-app check mods/accounts` passes with a test
`HERDR_APP_HOME`; in a test window with two contexts and four invented repos, `accounts.set:red` leaves only the Red
spaces in a filtering spaces clone and `goto.context.current` is `"red"`; `accounts.pin:red` on a Blue space writes
`data/accounts/spaces.json` and moves its chat-bar tag to Red.

## Filtering Herdr's own lists (clones)

Herdr's shipped Spaces, Agents and Tabs lists can't be narrowed by a mod yet: there is no filter API
([herdrdev/herdr-app#1666](https://github.com/herdrdev/herdr-app/issues/1666), "Mod API: let a mod narrow the shipped
Spaces, Agents and Tabs lists"). Until there is, a person who wants those lists to follow the view uses clones with a
few marked changes. This repo ships none: a clone is a snapshot of one Herdr version and goes stale. When Herdr ships
the API, accounts will use it and the person can delete the clones (point the layout back at `spaces`, `agents`, `tabs`).

**Never change `~/.config/herdr-app` without the person's yes.** Do the work in a test home first (AGENTS.md), show
what changes, then apply it in one step.

### Which mods to clone

| Shipped mod | Why | Change |
|---|---|---|
| `spaces` | the sidebar's space list | filter its rows |
| `agents` | the sidebar's agent list | filter its list |
| `new-menu` | the + menu that starts agents | prefix the agent's argv with the space's env |
| `tabs` | opens `new-menu` from its + button | open the cloned new-menu instead |
| `menu`, `pane` | only if another clone opens them by name and should open a clone | the `mod:` name in `openOverlay` |

Herdr 0.1.18 starts agents only from `new-menu`; grep a newer version's mods for `argv` and `knownAgents` to find new
places.

### The marked regions

Every change sits in a region a re-port can find again: a block between `// accounts: begin` and `// accounts: end`
lines (helpers, right after the last `import`), or a single line ending in `// accounts: <what>`, or an inline
`/* accounts: <what> */` inside a longer line. `shared` must be among the imports from `"herdr"` (it is in these mods
today).

The filter helper (spaces and agents):

```js
// accounts: begin. Show only what the context in view holds (shared "goto.context": current, spaces); all when unset.
const accountsShown = (spaceId) => { const h = shared("goto.context"), c = h?.spaces?.[spaceId]; return !h?.current || !c || c === h.current; };
// accounts: end
```

- `spaces`: where it returns its rows, `return out.filter(r => this.shown.has(r.w.id) && accountsShown(r.w.id)); // accounts: filter`
- `agents`: where it reads the list, `let list = agents().filter((a) => accountsShown(a.space)); // accounts: filter`

The env helper (new-menu), so an agent starts in its space's account:

```js
// accounts: begin. An agent starts with its space's context env (shared "goto.context": spaces, env; null unsets).
const accountsArgv = (argv, spaceId) => {
  const h = shared("goto.context"), env = h?.env?.[h?.spaces?.[spaceId]];
  const sets = Object.entries(env ?? {}).flatMap(([k, v]) => (v === null ? ["-u", k] : [`${k}=${v}`]));
  return sets.length && argv?.length ? ["env", ...sets, ...argv] : argv;
};
// accounts: end
```

and in both `run("tab.new", { …, argv: agent.run })` calls: `argv: accountsArgv(agent.run, space?.id) /* accounts: env */`.

`tabs`: `openOverlay({ mod: "new-menu-accounts" /* accounts: clone */, … })`.

Clone with `herdr-app do mod.clone '{"name":"spaces","as":"spaces-accounts"}'` (and `agents-accounts`,
`new-menu-accounts`, `tabs-accounts`), make the changes, run `herdr-app check` on each, then point the person's own
layout (a clone of `main`, never the shipped one) at the clones: `"content": {"mod": "spaces-accounts"}` and so on.

### Re-port after a Herdr update

Clones record `cloned_from: {name, version}` and are never updated. After a Herdr update:

1. Compare: `cloned_from.version` in each clone's `mod.json` against `herdr-app --version`. Same version: nothing to do.
2. In a test home on the new version, `mod.clone` each shipped mod fresh (same `as` names).
3. Diff the old clone against the fresh one and list every `accounts:` region in the old clone.
4. Copy the regions into the fresh clone at the matching places (a helper block after the last `import`, each marked
   line where the same code now lives). If the code a marked line changed is gone or reshaped, stop and tell the
   person what moved.
5. `herdr-app check` each fresh clone, then try it in the test window: switch views, see the lists follow, start an
   agent from the + menu and check its `env` (`hc get <terminal>`).
6. Show the person the diff between their clones and the fresh ones. With their yes, replace each clone folder in
   `~/.config/herdr-app/mods/` in one step and run `herdr-app check` there.
