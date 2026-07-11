# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end -->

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
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end -->