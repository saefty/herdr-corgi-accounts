# For agents: making Herdr's own lists follow the view

A person may ask you to make Herdr's Spaces, Agents or Tabs lists show only the account in view, or to start agents
from the + menu in the right account. Herdr has no API for that yet
([herdrdev/herdr-app#1666](https://github.com/herdrdev/herdr-app/issues/1666)); it takes clones of the shipped mods.

1. Follow [RECIPE.md, "Filtering Herdr's own lists (clones)"](../../RECIPE.md#filtering-herdrs-own-lists-clones)
   exactly: the same clone names, the same `accounts:` markers, nothing else changed in the clones.
2. Build and try it in a test home first (AGENTS.md, "Never work in the person's own Herdr").
3. **Never change anything in `~/.config/herdr-app` without the person's yes**: no clone, no layout edit, no config.
   Show what you will change, wait for the yes, then apply it in one step and run `herdr-app check` there.
4. After a Herdr update, re-port with the steps in the recipe; don't patch an old clone in place.
5. Use generic names in anything you write down or show (Blue, Red, `~/code`); the person's own accounts, paths and
   remotes stay in their config.
6. Once Herdr ships the filter API, tell the person: a new release of accounts will use it, and the clones can be removed.
