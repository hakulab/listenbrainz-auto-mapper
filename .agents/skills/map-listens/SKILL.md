---
name: map-listens
description: Research, link, and clean up unlinked ListenBrainz listens using recording evidence and a final coordinating-agent review. Use for requested ListenBrainz mapping or unmatched-listen cleanup.
---

# Map Listens

Find the recording behind each unlinked listen. A mapping applies to every occurrence of a recording MSID and preserves the submitted title and metadata. A deletion targets one `(listened_at, recording_msid)` occurrence.

## Authorization and review

- The coordinating agent makes the final decision on every link, classical substitution, and deletion. Examine the actual candidates and sources, and check each agent's proposal against the latest journals for that MSID.
- Honor authorization already granted for each action. When asked to review and execute, do both within scope. Obtain any missing authorization before applying actions.
- On large runs, mapping-check agents can research disjoint MSID groups from saved artifacts. The coordinator queues and paces API requests. Keep agents read-only against ListenBrainz. Use GPT-6 Luna (`gpt-6-luna`) for these agents. If unavailable, report the limitation before choosing another model.
- Make a best effort to find a match before considering deletion. Keep failed searches and unfinished research pending. Neither service outages nor a listen's language or script justify deletion.

## Collect a snapshot

From the repository root, enter `nix develop` for the pinned Python and uv. Use `LB_USER` and `LB_TOKEN` from `.env`. Workers share the checkout's `.venv`. Initialize it once with `uv sync --locked` if needed. Never sync or change dependencies while an account job may be running.

Keep snapshots, queries, evidence, decisions, plans, and execution and verification records under the ignored `runs/` directory. Never save tokens there. Replace the example count with the requested number of unlinked occurrences, or omit `"$count"` to use the [CLI default](../../../src/lb_mapper/cli/fetch_listens.py).

```bash
run="runs/$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$run"
count=100
```

Serialize ListenBrainz API and Labs requests in one process at a time per run, including health checks and verification. Both clients impose a fixed delay of [`LB_REQUEST_INTERVAL`](../../../src/lb_mapper/__init__.py) seconds before each request. During instability, add bounded backoff between commands or direct requests and avoid concurrent retry loops. Use one process for all MusicBrainz requests, including direct API research.

For recent listens, `fetch_listens` walks the history newest first until it finds enough unlinked occurrences or reaches the end.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.fetch_listens "$count" --output "$run/listens.json"
```

For large or sparse histories, fetch the enriched export recommended for [complete history](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html). Reuse the archive path and saved state file to resume. The export reader processes months newest first.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.export_history --output "$run/history.zip"

uv run \
  --no-sync \
  python -m lb_mapper.cli.fetch_listens "$count" \
    --output "$run/listens.json" \
    --export "$run/history.zip"
```

For a bounded time window, call [`ListenBrainzClient.iter_listens`](../../../src/lb_mapper/lb_client.py) in Python with the exclusive upper timestamp as `max_ts` and stop when listens fall below the lower bound. Follow [`cli/fetch_listens.py`](../../../src/lb_mapper/cli/fetch_listens.py) to save a snapshot with `user` and an `unlinked` array. For each unlinked listen, map `artist_name`, `track_name`, and `release_name` to `artist`, `track`, and `release` and preserve the other snapshot fields.

If the user wants new listens included during a long run, keep the original snapshot unchanged.

1. Scan the requested window periodically and once more before finishing. Overlap successive scans to catch late arrivals.
2. Compare each `(listened_at, recording_msid)` pair against all previous snapshots. Save only new unlinked occurrences in a separate snapshot per scan.
3. If an MSID recurs, confirm that the new listen identifies the same recording before reusing its mapping. Never carry a scheduled deletion over to another occurrence.

## Find candidates

Start with the submitted metadata. `lookup_batch` and `search_batch` group snapshot rows by MSID and retain every occurrence under `listens`. Join records by `recording_msid` from the snapshot throughout the run, since array positions can differ. Resolve conflicting metadata within a group before choosing a mapping.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.lookup_batch \
    --input "$run/listens.json" \
    --output "$run/exact.jsonl"
```

Labs normalizes pairs during bulk lookup. Request echoes and indices identify which input received a candidate. Different raw pairs can collide. Leave missing rows unresolved and never propagate hits between pairs based on normalization alone.

Review exact candidates, then run fuzzy search on unresolved groups. Write `unresolved.json` as a snapshot filtered to those `unlinked` listens or an array of objects with `recording_msid`, `artist`, and `track`.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.search_batch \
    --input "$run/unresolved.json" \
    --output "$run/labs.jsonl"
```

Reuse each [search journal](../../../src/lb_mapper/cli/search_journal.py) to skip successful queries and retry failures. A successful result supersedes an error only for the same MSID, source, operation, query, and page offset. If only the MSID differs, rerun the failed entry against the same journal to record the cached result without another request. Never count `status: error` as a miss. Labs can also return an empty result during a backend failure, so a Labs miss alone never establishes absence.

## Check recording identity

Treat exact and fuzzy hits as candidates regardless of score. A saved first-party listing suffices when it contains the relevant edition details. A search URL alone provides no identity evidence.

- **Track and release.** Follow the matching track on the source edition to its MusicBrainz recording. Multiple releases can share a recording even when bonus tracks shift its position.

  - Compare the track's title, credits, release date, disc and track numbers, and duration when available. Album listings can include performers from other tracks and show total durations for grouped works.
  - Check that the ISRC belongs to this track and not a neighboring one. A matching ISRC supports a link, but several recording entries can share it, including edits.
  - For similar titles, credits, or durations, compare the actual performers, arrangement, guest credits, and language on the source and candidate releases. Use track positions and neighboring tracks to distinguish versions with the same title and performers.
  - If the canonical title, credits, or duration differ, confirm the version independently with publisher track credits or a corroborated track ISRC. Leave unresolved conflicts pending.

- **Names and titles.** Require corroborating evidence for generic titles, ambiguous romanizations, similar spellings, shared given names, and kanji homophones.

- **Performance and version.** Check the singer or credited voice actor and the recording's `video` flag.

  - Rule out videos for audio listens. If the medium suggests video, check the publisher's track listing even when `video` is false.
  - For vocal tracks, rule out instrumentals and other singers. A vocal and its instrumental can have identical durations.
  - Distinguish studio and live versions, alternate takes, remixes, arrangements, TV edits, excerpts, and extended versions. Remastering alone usually preserves recording identity.

- **Classical substitutions.** Another performer is acceptable only for the same work, catalog number, key, movement, instrumentation, and arrangement. Preserve named arrangements.

  - Match the exact excerpt, complete movement, or group of movements on the source track. Compare track boundaries with the score before treating an abbreviated title as evidence of omitted music.
  - Use `link` when only the original recording's display credit differs. Identify any substituted performance explicitly in the decision.

## Recover missed matches

Choose recovery methods based on the evidence missing for each unresolved MSID.

### Check names and localized titles

Record verified aliases with their source and context. A flat bidirectional cache cannot establish one-to-one translations. Retry `lookup_batch` with an array of objects containing `recording_msid`, `artist`, and `track` and save the results in a separate journal such as `variants.jsonl`.

- Check native-script names, canonical romanizations, and localized titles in both directions. Preserve catalog tokens and mixed-script segments.
- Where supported, look up the same track ID across storefronts. Match by the returned ID, since result order can vary. Check differences in album or version.
- Try the base title without storefront album, film, or featured-artist suffixes. Search the exact native title with a reduced artist credit and again with the full combination, including featured artists. Verify the full credit and version after retrieval.

### Search MusicBrainz recordings

Write `queries.json` as an array of objects with `recording_msid` and either an `artist` / `track` pair or a Lucene `query`.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.search_batch \
    --input "$run/queries.json" \
    --output "$run/musicbrainz.jsonl" \
    --source musicbrainz
```

- Use [recording search fields](https://musicbrainz.org/doc/MusicBrainz_API/Search) such as `recording`, `artist`, `artistname`, `release`, `isrc`, and `comment`. The recording index lacks `composer` and `work`. Search catalog and movement tokens in `recording`, then inspect work relationships to establish the composer. Zero results from an unsupported field give no evidence of absence.
- When an `OR` query combines listens, keep each clause tied to its MSID and verify hits against each listen separately. Even a complete result set can contain hits for only one clause.
- Check `result_count` and `result_offset` for the whole query. Before counting a miss on partial results, complete a narrower search for each unresolved listen or fetch the remaining pages using `next_offset` as the next query's `offset`.

### Find releases and works

Use first-party track metadata, artist discographies, or publisher catalogs to identify the source edition. For endpoints outside `search_batch`, call [`mb_search._request`](../../../src/lb_mapper/mb_search.py) in Python to preserve request pacing.

- **Album URLs.** If a source provides a digital album URL or an ID that resolves to one, pass one URL as `resource` per `/url` lookup with `inc=release-rels`. When reviewing batch results from repeated `resource` parameters, match each echoed `resource` to the exact requested URL because the response can omit entries.

- **Releases.** Search the [release index](https://musicbrainz.org/doc/MusicBrainz_API/Search/ReleaseSearch) for the verified album and artist aliases. If a title or URL lookup misses, try the label catalog number (`catno`) or `barcode`.

  - Recheck the title, credits, and track position. Labels can reuse catalog numbers.
  - Inspect each relevant release's media and tracks with `inc=recordings+artist-credits`. Track and recording titles can differ, and a recording can credit the composer while the release credits performers.

- **Works.** Search the [work index](https://musicbrainz.org/doc/MusicBrainz_API/Search#Work) by title or alias with the composer's name in `artist`.

- **Browse by MBID.** If title searches miss, [browse](https://musicbrainz.org/doc/MusicBrainz_API#Browse) releases by verified artist MBID (`/release` with `artist`) or recordings by verified work MBID (`/recording` with `work`). For compilations, use `/release` with `track_artist` when the artist appears only in the track credits.

  - When browsing recordings, use `inc=artist-credits+isrcs`. Adding `releases` returns HTTP 400, so check releases during the canonical recording lookup.
  - Browse pages can be short. Add the number of returned items to the reported offset and continue until reaching the reported total.

### Before proposing deletion

Complete independent MusicBrainz recovery and review any partial results. A successful search can support deletion only after final review finds no acceptable recording.

- Search a distinctive title without the original artist restriction. For generic titles, use a verified alternate credit with release or catalog context.

- For romanized or translated metadata, inspect the native track listing and search its exact native title. Broaden localized searches to verified romanizations, credited composers, ensembles, and source album names.

- For classical music, search other performers of the same work and movement if the original performance remains unmatched.

  - Find performers in a label's listing for another edition with the same instrumentation and arrangement. Retry exact and fuzzy searches with their names and the movement title.
  - If a hit covers another movement or groups several movements, inspect the release for the source movement. Apply the [classical substitution criteria](#check-recording-identity) before selecting a performance.

## Record decisions

For every proposed mapping, repeat the [MusicBrainz command](#search-musicbrainz-recordings) with `recording_msid` and `recording_mbid` in each query object. This looks up the canonical recording with artist credits, releases, ISRCs, and work relationships. Copy the returned `id`, since a merge can redirect to a surviving MBID. Plan preparation requires a successful canonical lookup for each selected MSID and target in the journal.

Write `decisions.json` as an array with exactly one decision per snapshot MSID. Include `recording_msid`, `verdict`, `reason`, and `evidence` pointing to the queries and identity sources. Resolve conflicts and account for every occurrence.

- `link` selects the matching `recording_mbid`.
- `substitute` selects another classical performer's `recording_mbid` and explains the substitution.
- `delete` requires completed recovery, final review, and `search_complete: true`. It covers every snapshot occurrence in the group.
- `skip` leaves the group pending. State which queries failed or what research remains.

## Prepare and apply actions

Give every full plan, rebuild, subset, and retry its own unused filename. Keep each executed plan unchanged so you can match it to its journal.

Build the initial plan with `prepare`. It validates the decisions and canonical MusicBrainz lookups locally. Omit `--recordings` only when the plan contains no mappings.

```bash
plan="$run/batch-01.json"

uv run \
  --no-sync \
  python -m lb_mapper.cli.prepare "$run/listens.json" "$run/decisions.json" \
    --recordings "$run/musicbrainz.jsonl" \
    --output "$plan"
```

Match each action to its decision in `decisions.json` by `recording_msid` before checking authorization. Both `link` and `substitute` become entries in `mappings`. Each `delete` expands into separate `deletions` entries, so check authorization for each `(listened_at, recording_msid)` pair.

Use the full plan only when every action is authorized and still outstanding. For partial authorization, copy the same `user` and only the authorized actions into a separate file. Select that file before the dry run, for example with `plan="$run/batch-02.json"`.

Dry-run the selected plan without sending requests. Use the same file for `--apply`.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.execute --input "$plan"
```

Only `--apply` mutates mappings or listens. It verifies that `LB_USER` matches the plan `user` and owns `LB_TOKEN`, then checks account state before each action. Write the outcomes to a journal named after the selected plan.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.execute \
    --input "$plan" \
    --output "${plan%.json}.jsonl" \
    --apply
```

### Account state and conflicts

An export can list an MSID as unlinked even when a manual mapping exists. Reuse reviewed identities when the evidence still applies.

- An existing mapping that matches the decision returns `unchanged` without a write. An absent mapping is submitted and confirmed by readback.
- An absent listen returns `absent` without a write. Execution refuses to delete a listen that is now linked or manually mapped.

Review any changed listen or mapping before rebuilding or retrying. For a mapping conflict, [verify the affected mapping](#verify-and-report). If it still exists, look up `actual_recording_mbid` in MusicBrainz and review its canonical identity. To replace it after review, copy the observed `actual_recording_mbid` into the decision's `previous_recording_mbid`, even if MusicBrainz redirects to another ID. Any other existing mapping remains a conflict.

Later actions can succeed after a conflict. [Reconcile the entire batch](#resume-after-a-conflict-or-interruption) before retrying.

## Resume after a conflict or interruption

If you encounter an HTTP error, invalid JSON, or an unexpected response such as HTML with HTTP 200, pause new account commands until a bounded health check returns the expected JSON. HTTP 200 alone does not establish that ListenBrainz accepted a write.

1. Reconcile every executed plan against all execution and verification journals, including records after the first error. `execute` appends outcomes without skipping actions from earlier attempts.

   An error record may omit the request stage. Unless the evidence places the failure before the POST, assume the write may have reached the server. A crash can leave the last journal entry truncated or missing after submission. Treat the first action without a complete outcome as uncertain.

   - Match mappings by `recording_msid` and exclude confirmed targets. [Read back uncertain mappings](#verify-and-report) before retrying.
   - Match deletions by `(listened_at, recording_msid)` and exclude `absent` occurrences and every `scheduled` request. If submission is uncertain, keep the occurrence out of the retry plan until you establish what happened. A `pending` observation alone cannot rule out a queued request.

2. If review changed `decisions.json`, [run `prepare` again](#prepare-and-apply-actions) with a fresh output path. This rebuilds the full plan, including actions that may already have succeeded. Otherwise, start from the plan you ran.

3. Select only the remaining authorized actions for a new retry plan with the same `user`. Set `plan` to that file and repeat the dry run and `--apply` with it.

## Verify and report

Once ListenBrainz accepts a deletion, submission is complete. Check for removal only if the user requests confirmation. For that check or a mapping audit, copy the plan's `user` and only the `mappings` or `deletions` entries to check into `verify.json`.

```bash
uv run \
  --no-sync \
  python -m lb_mapper.cli.verify \
    --input "$run/verify.json" \
    --output "$run/verification.jsonl"
```

Verification appends timestamped observations. Use the latest observation across journals for each mapping or deletion. Verification exits 1 for errors or mapping mismatches and 2 for pending deletions alone.

Report mapped MSIDs, affected occurrences, substitutions, pending research, errors, and deletion states separately. [Deletion processing](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) usually runs shortly after the hour. Report accepted requests as `scheduled` and a listen as deleted only after verification returns `absent`.
