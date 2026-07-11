# PR Response Doc — CineLog Watchlist Feature
## AI Usage

I used Claude throughout this project for orientation and verification, not for making the design decisions themselves:
- **Codebase orientation:** Used Claude to walk through unfamiliar files (`models.py`, `services/collection_service.py`, `routes/watchlist/watchlist.py`) and explain what existing patterns (naming conventions, exception handling, fixture structure) I needed to follow for each review comment.
- **Code verification, not code generation:** For Comments 1–3 and 6, I wrote the actual code changes myself and had Claude check them against the established patterns before committing — for example, confirming my `AlreadyInWatchlistError` dedup check matched `add_to_collection()`'s query-then-raise structure, and catching a placement inconsistency (exception class defined after the function instead of before, per convention).
- **Debugging:** Claude helped me diagnose a real bug my own test caught — `get_watchlist()` crashed with `AttributeError` because `Film` had no relationship configured for `WatchlistEntry`. It also helped me recover from a tangled interactive rebase (accidentally reopening an editor mid-replay) without losing any commits.
- **Comments 4 and 5 (design decisions):** I wrote both positions and reasoning myself. I did not ask Claude to draft an argument for either — Claude's role here was limited to orientation questions (e.g., whether the codebase had any existing visibility-toggle logic) before I wrote my own reasoning.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` convention (`add_to_collection`, `remove_from_collection`). Updated the two call sites in `routes/watchlist.py`: the import and the function call in `add_film()`.
**How I verified:** Searched the codebase for remaining references to `save_to_watchlist` — none found. Ran `pytest tests/ -v`, all 4 existing tests still pass.

## Comment 2 — Deduplication
**What I did:** Added an `AlreadyInWatchlistError` exception to `watchlist_service.py`, defined alongside the module's imports to match the placement convention in `collection_service.py`. Updated `add_to_watchlist()` to check for an existing `WatchlistEntry` with the same `user_id` and `film_id` before creating a new entry — raises `AlreadyInWatchlistError` if found, instead of creating a duplicate.
**How I verified:** Reviewed against the exact pattern in `add_to_collection()` (query → check → raise, before entry creation). Ran `pytest tests/ -v` — all 4 existing tests still pass.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py`, following the fixture and assertion pattern from `test_collection.py`. Wrote three tests: happy-path creation, duplicate detection (`AlreadyInWatchlistError`), and nonexistent film (`FilmNotFoundError`). Reused the same `app`/`sample_user`/`sample_film` fixture structure, since no shared `conftest.py` exists in this repo.
**How I verified:** Ran `pytest tests/test_watchlist.py -v` — all 3 pass. Ran full `pytest tests/ -v` to confirm no regressions in `test_collection.py`.

## Comment 4 — Default visibility
**My position:** Keep the default as `public=True`.
**Reasoning:** CineLog is a community app centered on discovery — public watchlists let users see what friends and others are excited to watch, which supports the social/recommendation experience the app is built around. Defaulting to public removes friction for the common case rather than requiring users to opt in to the app's core social feature.
**Tradeoff acknowledged:** A watchlist reflects intent, not confirmed behavior, and some users may not want half-formed interests visible by default — this is a legitimate privacy concern, especially for users who join primarily to track personal viewing rather than socialize. On balance, the social benefit for CineLog's use case outweighs this for most users, provided visibility can be changed on a per-entry basis if needed.

## Comment 5 — Sort order
**My position:** Agree with the maintainer — switch the default to date added, newest first.
**Reasoning:** `get_collection()` already sorts by `date_added.desc()`, so matching that convention keeps the app consistent across similar features. It also better fits how a watchlist is actually used: the most recently added films are usually the ones top of mind, so surfacing those first reduces scrolling to find something to watch.
**Engagement with reviewer's point:** The reviewer left this open for discussion rather than mandating it, so it's worth naming the tradeoff: alphabetical order is genuinely better for locating a specific title in a large watchlist. Rather than treating this as a binary, I'd frame date-added as the right *default* while leaving room for alphabetical as an optional sort preference down the line — the default should optimize for the common "what should I watch" case, not the search case.
**Code change:** Updated `get_watchlist()` in `services/watchlist_service.py` to sort by `WatchlistEntry.date_added.desc()`, matching `get_collection()`'s pattern. Added `test_get_watchlist_returns_newest_first` to `test_watchlist.py`, following the equivalent test in `test_collection.py`.

**Bug found while testing:** Writing this test surfaced a pre-existing bug unrelated to my changes — `Film` only had a `collection_entries` relationship in `models.py`, with no equivalent for `WatchlistEntry`. This meant `entry.film` in `get_watchlist()` would always raise `AttributeError`, so the endpoint was broken from the start (untested until now). Fixed by adding `watchlist_entries = db.relationship("WatchlistEntry", backref="film", lazy=True)` to the `Film` model, mirroring the existing `collection_entries` line.

## Comment 6 — Rebase
**What conflicted:** Rebasing `feature/watchlist` onto `upstream/main` produced a conflict in `.gitignore` (both branches added one independently — resolved by merging both sets of ignore patterns). The deeper issue wasn't a textual conflict but a silent one: the auto-merge of `models.py` dropped the `WatchlistEntry` class entirely, since upstream's `main` never contained it and the UUID-migration commit only touched `User`, `Film`, and `CollectionEntry`. This wasn't caught by git as a conflict — it just silently disappeared, and only surfaced as an `ImportError` when running the test suite.
**How I resolved it:** Re-added the `WatchlistEntry` model to `models.py`, updating `film_id` from `db.Integer` to `db.String(36)` to match the new UUID `Film.id`. Updated `add_to_watchlist()`'s docstring in `watchlist_service.py` to reflect `film_id` as a UUID string rather than an integer. Updated the fake ID in `test_add_to_watchlist_nonexistent_film_raises` from `999999` to a UUID-formatted string, matching the pattern in `test_collection.py`. Fixed a stale docstring in `routes/watchlist/watchlist.py` describing `film_id` as an int.
**How I verified no conflict remains:** Ran `pytest tests/ -v` after each fix — all 8 tests pass. Confirmed via `grep` that `WatchlistEntry` and its UUID-typed `film_id` column exist correctly in `models.py`, and manually reviewed `routes/watchlist/watchlist.py` for any remaining integer-casting logic (none found).

## Commit History Screenshot

![commit history](screenshots/commit-history.png)

## PR Description
## What this PR does

Adds a watchlist feature to CineLog, allowing users to save films they want to watch (as distinct from the existing collection feature, which tracks films already watched). Includes a new `WatchlistEntry` model, service functions (`add_to_watchlist`, `get_watchlist`), and REST endpoints (`GET /watchlist/<user_id>`, `POST /watchlist/<user_id>/add`).

This PR addresses all six review comments from @dev-lead:
1. Renamed `save_to_watchlist()` to `add_to_watchlist()` to match the project's `verb_to_noun` naming convention.
2. Added deduplication — attempting to add a film already on the watchlist now raises `AlreadyInWatchlistError` instead of creating a duplicate entry.
3. Added `tests/test_watchlist.py`, covering the happy path, duplicate handling, and nonexistent film IDs.
4. Documented the default visibility decision (see below).
5. Documented the sort order decision (see below).
6. Rebased onto `main` to pick up the film ID UUID migration, and fixed a watchlist-specific issue the rebase surfaced (see Bug Found below).

## Design decisions

**Default visibility (`public=True`):** Kept the default as public. CineLog is a community/discovery app, and public watchlists support that core use case — seeing what others want to watch, getting recommendations — without requiring extra setup from users. The tradeoff is that a watchlist reflects intent rather than confirmed behavior, which some users may consider more private than a collection; this can be addressed by allowing per-entry visibility changes if needed later.

**Sort order (date added vs. alphabetical):** Changed the default from alphabetical to date-added (newest first), matching @dev-lead's preference and `get_collection()`'s existing convention. This surfaces what a user is currently interested in rather than requiring them to scroll a large list, while keeping the door open for alphabetical as an optional, non-default sort in the future.

## Bug found during rebase

Rebasing onto `main` (which migrated `Film.id` from integer to UUID) caused the `WatchlistEntry` model to be silently dropped from `models.py` during auto-merge, since it didn't exist on `main` at all. This wasn't flagged as a conflict — it just disappeared, and only surfaced as an `ImportError` when running the test suite. Re-added `WatchlistEntry` with the corrected UUID-typed `film_id` column, and updated stale integer references in docstrings and test fixtures accordingly.

## How to test manually

1. Install dependencies and start the app:
```bash
   pip install -r requirements.txt
   python app.py
```
2. Create a user and a film via the existing endpoints (or use seeded data if available).
3. Add a film to the watchlist:
```bash
   curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_id>"}'
```
4. View the watchlist (should show the film just added, newest first):
```bash
   curl http://127.0.0.1:5000/watchlist/<user_id>
```
5. Try adding the same film again — should return an error rather than a duplicate entry.
6. Try adding a nonexistent film ID — should return a `FilmNotFoundError`-based error, not a raw database exception.

Alternatively, run the automated test suite:
```bash
pytest tests/ -v
```