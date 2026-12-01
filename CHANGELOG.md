# Changelog

## 0.1.0 (2026-12-01)

### Features

- accounts: "All · <label> · <label>" chips that pick which account Herdr shows, with a red chip for a hidden account
  whose agent waits for you
- accounts: a space's account from folder and git remote rules (first match wins), the view it was made in, or a pin
  from the space list (right-click the block)
- accounts: publishes `goto.context` and `pr-review.contexts` from one config, plus `accounts.view` and
  `accounts.api`; takes Go to's and the chat bar's requests on `accounts.request`
- accounts: commands `accounts.next`, `accounts.set:<id>`, `accounts.spaces`, `accounts.pin:<id>`

### Other

- docs: the recipe for filtering Herdr's own lists with clones until Herdr has a filter API
