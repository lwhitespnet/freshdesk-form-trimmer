# freshdesk-form-trimmer

Project guide for any agent working in this repo.
[`README.md`](README.md) is the overview; this file says where to start and how changes land.

## Where to start

1. [`README.md`](README.md) says only that the repo is for testing.
2. `app.js`: Freshdesk app code that, on `app.activated`, hides ticket fields not on the ticket's portal form, keeping a fixed list of core fields.
3. `index.html`: a standalone test page that simulates the same field-hiding logic and logs what would be hidden; it cannot hide real Freshdesk fields.
4. `style.css`: minimal shared styles.
5. `LICENSE`: the repo's licence.

## How changes land

- Solo repo: write straight to `main`.
- This repo is public: keep internal hostnames, people and account details out of it.
- Never commit secrets or credentials.
- Update `README.md` if the purpose or status of the app changes.

## Working preferences

`.claude/rules/00-working-with-me.md` and `AGENTS.md` are Landon's working preferences, installed by `landon1850/agent-profiles`.
Project rules belong here or in the repo's docs, not in those files.
