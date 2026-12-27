# Improvements

The daily Claude job (`.github/workflows/claude-daily.yml`) works through this list, one item per run, in section order: Bugs, Security, Tests, Improvements, Features. Edit it freely: reorder, delete or add items. Mark an item `(needs Yogi)` to keep the job away from it.

The starting items come from a quick read of the code on 27 Dec 2026, so the job checks that each one still applies before working on it.

Merges here stay manual: `web/` has no test or lint scripts yet, so CI checks very little of it.

## Bugs

- [ ] None known yet. Add any you hit.

## Security

- [ ] Add tests for `web/lib/auth.js`: wrong passcode, missing or tampered cookie.

## Tests

- [ ] `web/lib/metrics.js` (`confusion`, `rocAuc`, `alertEvents`, `footageMetrics`, `sweep`) has no tests. Add `node --test` tests and a `test` script in `web/package.json`, so CI starts running them.
- [ ] Add pytest unit tests for `worker/video.py` frame sampling on a tiny generated clip.

## Improvements

- [ ] Add an ESLint flat config and a `lint` script to `web/`.

## Features

- [ ] None queued. Add ideas here.

## Done
