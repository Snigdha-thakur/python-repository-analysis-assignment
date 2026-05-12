# Part 3: Prompt Preparation

## Selected PR: beets — [PR #3279: Missing plugin 'total' field support](https://github.com/beetbox/beets/pull/3279)

---

## 3.1.1 Repository Context

`beets` is a command-line tool for people who take their music libraries seriously. At its core, it's a music tagger and organizer — you point it at a folder of audio files, and it goes out to MusicBrainz (a community-maintained music database) to fetch the correct metadata, renames and moves the files according to a template you define, and stores everything in a local SQLite database so you can query your collection like a database.

The intended users are technically comfortable music enthusiasts — people who have thousands of albums ripped from CDs or downloaded over the years and want everything consistently tagged and organized. It's not a streaming service replacement; it's for people who own their music files locally and care deeply about whether the "Album Artist" tag is correct or whether the track numbers are properly formatted.

The problem domain is digital asset management for audio. This involves reading and writing audio metadata formats like ID3 (for MP3s) and Vorbis comments (for FLAC files), matching files to the correct MusicBrainz release using fuzzy matching algorithms, and maintaining a queryable index of everything in the library.

What makes `beets` particularly interesting architecturally is that almost everything beyond the core import and database logic is implemented as a plugin. Features like fetching album art, finding missing tracks, checking for duplicates, or even playing music are all optional plugins that hook into the core event system. This makes the codebase modular and relatively easy to extend without touching the core.

---

## 3.1.2 Pull Request Description

This PR targets the `missing` plugin, which is one of the utility plugins in `beets` that helps users audit their library. The specific problem it solves is that the plugin wasn't properly using the `tracktotal` metadata field when determining which tracks are absent from an album.

Every properly tagged album has a `tracktotal` field (sometimes written as `totaltracks`) that says how many tracks the album contains. For example, a 12-track album should have `tracktotal = 12` on every track. Before this PR, the `missing` plugin was either ignoring this field or not using it consistently, which meant it could miss gaps at the end of an album. If you had tracks 1 through 10 of a 12-track album, the plugin might not flag tracks 11 and 12 as missing because there was no "gap" in the sequence it could detect — the sequence just ended at 10.

The previous behavior relied on detecting gaps within the existing track numbers. The new behavior anchors the comparison to the `tracktotal` value, building a full expected range and comparing it against what's actually in the library. This is a more correct and complete approach. The change also preserves backward compatibility — if an album doesn't have a `tracktotal` tag set, the plugin falls back to the old gap-detection method so nothing breaks for users with inconsistently tagged libraries.

---

## 3.1.3 Acceptance Criteria

✓ When running `beet missing` on an album that has 10 tracks but a `tracktotal` of 12, the output must list tracks 11 and 12 as missing.

✓ When an album is fully complete (the number of tracks in the library equals `tracktotal`), it must not appear in the missing tracks output at all.

✓ The implementation must handle albums where `tracktotal` is not set or is zero by falling back to the existing sequential gap-detection logic without throwing an error.

✓ For multi-disc albums, the missing track check must be scoped per disc so that track 1 of disc 2 is not confused with track 1 of disc 1.

✓ If `tracktotal` contains a non-integer value (e.g., a string or null due to a bad tag), the plugin must catch the error gracefully and skip the total-based check for that album rather than crashing.

✓ All existing tests in `test/test_missing.py` must continue to pass after the change.

✓ A new test case must be added that specifically covers the scenario where an album has fewer tracks than its `tracktotal` value indicates.

---

## 3.1.4 Edge Cases

**1. Missing or zero `tracktotal` field**
Some albums — especially older rips or files tagged with basic software — don't have a `tracktotal` field at all, or it's set to 0. The plugin must not crash in this scenario. It should detect the absence of a valid total and silently fall back to the old behavior, treating the highest track number present as the implied total.

**2. `tracktotal` is smaller than the actual number of tracks present**
This is a data integrity issue that can happen when someone manually edits tags incorrectly. For example, an album might have 14 tracks on disk but `tracktotal = 12`. The plugin should not report negative missing tracks or behave unpredictably. The safest behavior is to trust the files on disk and either log a warning or skip the total-based check for that album.

**3. Non-contiguous track numbers with a valid `tracktotal`**
If an album has tracks numbered 1, 2, 4, 5 with a `tracktotal` of 5, the plugin must correctly identify track 3 as missing — not just check whether the count of tracks equals the total. The comparison must be set-based (expected indices vs. actual indices), not just a count comparison.

**4. `tracktotal` stored as a string or float**
Depending on the tagging software used, `tracktotal` might come through as `"12"` (a string) or `12.0` (a float). The implementation should cast it to an integer safely using a try/except around `int()` rather than assuming the type.

---

## 3.1.5 Initial Prompt

**Task:** Implement an enhancement to the `missing` plugin in the `beets` repository so that it correctly uses the `tracktotal` metadata field to identify missing tracks in a user's music library.

---

**Repository Background:**

`beets` is a Python-based music library manager. It stores music metadata in a local SQLite database and provides a plugin system for extending functionality. The plugin you are modifying is located at `beetsplug/missing.py`. Its job is to scan the library and report tracks that are absent from an album based on what the metadata says should be there. The existing tests for this plugin are in `test/test_missing.py`.

---

**What Needs to Change:**

The current implementation of the `missing` plugin does not reliably use the `tracktotal` field from album metadata. Your task is to update the logic so that:

1. The plugin reads the `tracktotal` attribute from each album's items using the beets library query interface.
2. It constructs a complete set of expected track numbers — a range from 1 to `tracktotal` (inclusive).
3. It compares that expected set against the set of track numbers that actually exist in the library for that album.
4. The difference (expected minus actual) is reported as the missing tracks.
5. If `tracktotal` is absent, zero, or not a valid integer, the plugin must fall back to the existing behavior without raising an exception.

---

**Acceptance Criteria to Satisfy:**

- An album with 10 tracks present but `tracktotal = 12` must report tracks 11 and 12 as missing.
- A complete album (tracks present == `tracktotal`) must not appear in the output.
- Invalid or missing `tracktotal` values must be handled gracefully with a fallback.
- Multi-disc albums must be handled per disc to avoid cross-disc track number collisions.
- All existing tests must pass. Add at least one new test in `test/test_missing.py` that covers an album where `tracktotal` is greater than the number of tracks present.

---

**Edge Cases to Handle:**

- `tracktotal` is `None`, `0`, or an empty string — skip the total-based check for that album.
- `tracktotal` is less than the number of tracks actually present — do not report negative missing counts; log a warning if possible.
- Track numbers are non-contiguous (e.g., 1, 2, 4) with a valid `tracktotal` — use set difference, not a simple count.
- `tracktotal` is stored as a string or float — cast to `int` safely inside a try/except block.

---

**Deliverables:**

- Updated `beetsplug/missing.py` with the new logic
- Updated `test/test_missing.py` with at least one new test case covering the `tracktotal` scenario
- The changes should be minimal and focused — do not refactor unrelated parts of the file

---

**Style Notes:**

- Follow the existing code style in `missing.py` (PEP 8, existing variable naming conventions)
- Keep the fallback behavior intact so users with untagged libraries are not affected
- Add a brief inline comment explaining the `tracktotal` comparison logic for future maintainers
