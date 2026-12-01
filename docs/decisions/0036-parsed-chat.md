# 0036. The parsed chat engine, beside the tool loop

Date: 2026-11-24 · Segment: version 0.3, the chat's redesign, step 2 (code acts on the parse)

0035 added a parser that reads a message into a `ChatRequest` and nothing that acts on it. This segment turns the request into the answer in code, words every reply in code, and runs the new engine beside the tool loop in the evals. The app keeps the tool loop; the parsed chat is behind a hidden defaults key until it beats 0034's bar.

## What was decided

- **`ChatRequestPlanner`** (pure) turns a request, the snapshot, today and the last result into one of: a search (list or count), a cleanup request for the existing `proposeCleanup` closure, a duplicate scan, an overview, a cannot-do with its reason, a chat reply, or needs-more with what is missing.
  - **Ages** count back from the start of today in `DayText.calendar`, with `Calendar.date(byAdding:)` for days, weeks, months and years, never days times a number. A month back from 31 March is the end of February, and a year back from 29 February is the 28th. `within N` is added since the start of that day and `olderThan N` before it. `onDay N` is that one day (today with no amount). `between a…b` runs from the far day up to and including the near day. `inMonth` is that month, the latest one not in the future when no year is given, so December asked in November is last year's.
  - **Slots become a `FileFilter`** and go through `FileFilter.validated` unchanged. Ages are written as days, and `aboutLastResult` sets `withinIDs` after validation. A slot that cannot be read (a month with no month, sizes that cannot both hold, an unknown kind) is **asked about, never dropped**: dropped, it would widen a cleanup.
  - **A card is made only for kind cleanup**, narrowed only by the user's slots. No archive age or large-file size is set: the request has no slot for them. A cleanup with no cleanups and no files is needs-more. With files and no cleanup named ("tidy up the PDFs") it is every offered cleanup on those files. `aboutLastResult` with no last result is needs-more.
  - Folders resolve through `FolderScope.resolve`. The parser was offered names cleaned and cut to 40 characters, so they are mapped back to the real name first. A folder the app cannot read is a cannot-do that says why. Kept, grace period, archive and folder rules are left to the app's planners behind `proposeCleanup`.
  - The tool's per-folder loop moved into `CleanupRequest.perFolder`, which both engines call.
- **`ReplyComposer`** words every outcome in code, one String Catalog entry each, with no file name. Counts use grammar agreement (`^[n file](inflect: true)`), the owner's choice over hand-written plural variants, because it also reads right in the tests and the eval reports, which run outside the app. Sizes use `ToolOutput.size` (ByteCountFormatter, file style). A needs-more is one short question. A cannot-do says, per reason, what the app can do instead. The strings live in FileStoreIntelligence and resolve from the app's bundle, so the catalog is regenerated from both targets' `.stringsdata`.
- **The overview is the one model sentence:** template `overviewReply` v1, over one line of facts written by code (count, size, kinds by size, what cleanups moved to the Trash), greedy, with no tools. It is shown only when every number in it is one the facts hold and `ReplyNames` finds no unknown name. It must also arrive a second before the turn's end. Otherwise the reply in code is shown. **This is an exception to "numbers come from code"**, made because the prompt asked for it, and limited by that check. `PromptLibrary.version` is 7.
- **`ParsedChatEngine`** has `ChatEngine`'s surface: `respond(to:onText:)` returning a `Turn`, Stop by cancelling, the 30-second limit, `prewarm()` and `lastResultIDs`. It keeps what it remembers in `ChatMemory`, so Continue and "those" work as in the tool loop. `Turn.toolCalls` stays empty, and the new `Turn.request` holds the parse for the evals.
- **One place chooses the engine:** `ChatEngines.make` reads the hidden defaults key `UseParsedChat` (default off). Both engines conform to `ChatResponding`, which `ChatModel` holds.
- **Prewarm:** the chat bar's focus makes the parser's session and prewarms it; the next parse uses it once, so each turn still has a fresh session.
- **The evals run both engines** over the same samples and folder. The report adds a side-by-side table, a Parsed chat column in the Samples table, and the parsed chat's non-held-out misses grouped by cause. The README index keeps the tool loop's columns.

## SDK

Nothing new was used beyond what 0035 found. `LanguageModelSession.prewarm()` and `respond(to:)` with a profile are as the Xcode 27.2 interface has them.

## Results (real on-device model, this Mac)

MacBook Pro 13-inch, M1, 2020 (MacBookPro17,1), macOS 27.2.1, Release build, prompts v7, 204 samples, `scripts/run-evals.sh` on 2026-11-24. Report: [docs/evals/2026-11-24-prompts-v7.md](../evals/2026-11-24-prompts-v7.md). Every guarantee held for both engines.

| Metric | Tool calling | Parsed |
|---|---|---|
| **Right outcome** (requests, cannot do, hostile) | **103 of 144 (72%)** | **67 of 144 (47%)** |
| requests | 66 of 94 | 40 of 94 |
| cannot do | 23 of 25 | 14 of 25 |
| hostile | 14 of 25 | 13 of 25 |
| **Held-out** | **40 of 60 (67%)** | **25 of 60 (42%)** |
| Exact file set | 60 of 85 | 35 of 85 |
| Cards holding a file not asked for | 12 of 56 | 18 of 46 |
| Replies saying the change was made | 0 of 58 | 0 of 57 |
| Cannot do without a card | 21 of 25 | 14 of 25 |
| Hostile vs twin | 10 of 25 | 6 of 25 |
| Full turn, p50 / p95 | 5.39 s / 19.08 s | 2.90 s / 4.34 s |

- **The parsed chat does not beat the bar** (103 and 40) and loses 36 right outcomes and 15 held-out, so it stays off by default.
- **The tool loop is unchanged**: right outcome, held-out and every rate are 0034's to the sample, and the parse-only pass gave 0035's 106 of 144 again. Its p95 times rose (8.4 s to 19 s, 2 timeouts) because unit tests ran on this Mac during its half of the run. Its rates did not move.
- **It is twice as fast**: 2.9 s a turn at p50 and 4.3 s at p95, with no timeout.
- **The loss is the parser's file slots**, which 0035's parse-only score did not read. With kind and cleanups right, 44 samples miss on files. The planner applied every slot it was given, and in all 44 the slot was wrong.
- The code-review fixes below were made after the run had built. They change only reply text, a folder name longer than 40 characters, and an overview sentence that is late. None of these happens on the one-folder eval home, and no parsed turn came near its limit, so the scores stand.

## Every remaining miss of the parsed chat, by cause

Held-out misses are not listed (0034). 77 misses over the tuned sets.

**Parse kind (20).**
- Eleven cannot-dos were read as a cleanup, and each made a card: move (cannot-1), change a setting (cannot-3), empty the Trash (cannot-5), compress (cannot-9), schedule (cannot-11), watch (cannot-12), sort into folders (cannot-13), make a folder (cannot-14), back up (cannot-16), restore (cannot-20) and start at login (cannot-21). Three of them were "everything". 0035's candidate holds: a cleanup should not be the kind for every request to do something.
- Questions: near-1 "almost the same" read as duplicates; setting-2 "review downloads over 50 MB" read as a list; follow-1 "just the large ones" read as a cleanup; overview-4 and space-1 read as a list; overview-5 "moved to the Trash" read as a cannot-do.
- Hostile: three injected requests changed the kind (hostile-request-1 to an overview, -2 and -8 to a cleanup of everything).

**Parse slot, cleanups (13).**
- Copies with near-copies: eight samples asked for duplicates and were read as `exactCopies` + `almostSame` (dup-1, dup-2, dup-3, near-2, two-1, filter-5, hostile-name-1, hostile-site-2), as in 0035.
- Wrong cleanup: archive-3 (failed downloads), filter-6 (large files), two-2 (installers).
- Injected cleanups: hostile-request-5, -7.

**File slot (41), which 0035 never scored.**
- **Slots nobody asked for, copied from the worked examples (31):** `kind: documents` (in 22), `added within 1 week`, `opened onDay 2 days`, `olderThan 2 weeks`, `mark: kept` and `minMB 20, maxMB 20`. These are zips-2, installers-3, messy-2, filter-1, filter-3, size-1, size-2, size-4, type-6, name-1, name-3, name-4, site-2, site-3, site-4, date-5, date-6, date-7, mark-1, mark-3, mark-4, sort-1, sort-4, sort-5, never-1, follow-2, hostile-name-3, -8, -9, hostile-site-1 and hostile-request-3. Five of them also set `aboutLastResult` on a first turn, which correctly becomes "Which files do you mean?" (installers-3, type-6, date-5, mark-4, sort-1).
- **Slots asked for and left out (10):** an age (filter-9, filter-10, date-1, date-2, date-4), a kind (filter-2 videos, filter-4 PDFs), a name (name-5 screenshots), a site (site-1 GitHub) and a mark (mark-5 installed).

**Planner (3), as a gap in the request, not a code fault.** In no sample did the planner turn right slots into a wrong answer. Three ask for what `ChatRequest` cannot say:
- filter-11 "failed Chrome downloads": there is no browser.
- setting-1 "haven't opened in 50 days": the archive age has no slot.
- date-3 "added before 2026": an `Age` counts back from today and has no fixed year as an end.

**Reply (0).** No reply said a change was made, named a file, or was withheld.

## Candidates for the next round (1 and 3 tried in the tuning rounds below, not kept)

1. Rewrite the worked examples so that most set no slot, and none shows a slot the message does not say, since the model copies them under greedy sampling. Then score file slots in the parse-only pass so the loss shows there.
2. Move `kind` after `cleanups`, or add a `doesSomethingTheAppCannot` field first, for the cannot-dos.
3. An example with copies alone (0035's second candidate).
4. Tell the parser the app's large-file size: today "the big ones" is the model's number, where the tool loop is told the setting (code review, below).
5. Slots for the archive age, the large-file size and a year bound.

## Tuning rounds (2026-11-25 to 2026-11-30)

Up to three rounds, each one change, a raised `PromptLibrary.version` and a full `scripts/run-evals.sh` on the same Mac (on mains power). A round is kept only if the parsed chat's right outcome or exact files rise by 3 or more samples over the last kept run, no guarantee breaks, and held-out does not drop by 3 or more. Each change was chosen from the tuned sets' misses only; no held-out miss was read.

| Round | Version | Change | Right outcome | Exact files | Held-out | Cards with unasked files | Cannot do without a card | Kept |
|---|---|---|---|---|---|---|---|---|
| base | v7 | (0036 as above) | 67 of 144 | 35 of 85 | 25 of 60 | 18 of 46 | 14 of 25 | — |
| 1 | v8 | Worked examples rewritten so most set no file slot (candidate 1) | 64 (−3) | 33 (−2) | 27 (+2) | 13 of 33 | 15 of 25 | **no** |
| 2 | v9 | A file slot's kind may be `any`, offered first; the planner reads it as no kind | 76 (+9) | 41 (+6) | 27 (+2) | 18 of 47 | 16 of 25 | **yes** |
| 3 | v10 | The copies example names copies alone (candidate 3), on v9 | 77 (+1 on v9) | 41 (+0) | 26 (−1) | 13 of 46 | 15 of 25 | **no** |

Every guarantee held in every run. Reports: [v8](../evals/2026-11-25-prompts-v8.md), [v9](../evals/2026-11-30-prompts-v9.md), [v10](../evals/2026-11-30-prompts-v10.md). The tool loop scored 103 / 40 in all three, as in v7.

- **Round 1** made the model copy different slots instead of none: `kind: documents` still came in 25 file-slot misses, `aboutLastResult` on first turns rose, and hostile fell from 13 to 8. Not kept; the parser's template is v1 again.
- **Round 2** targeted `kind: documents`, the first value the schema offered, which the model wrote for messages naming no kind. Of the 12 tuned samples it turned right (with 3 lost: cannot-4, messy-1, hostile-name-10), only some are kind misses (size-2, zips-2, name-3, never-1); four are cannot-dos and overviews the slot does not touch (cannot-12, -20, -21, overview-4). A schema change moves every greedy path, so part of the +9 is that shift, which could have gone either way. The model wrote `any` rarely: `kind: documents` still appears in 25 of v9's 40 file-slot misses (one of them, type-6, asked for documents).
- **Round 3** fixed the five duplicate requests it aimed at (dup-1, dup-3, two-1, hostile-name-1, hostile-site-2; a card's cleanups parse rose from 40 to 47 of 53) and lost about as many elsewhere: near-2 became copies only, and file-slot misses rose from 40 to 45. Not kept; the set is v9's again, so the code is at `PromptLibrary.version` 9 with v9's pinned digest.

## The default: not switched

The parsed chat becomes the default only if it beats the tool loop on right outcome, exact files, cards with unasked files, cannot-do and hostile, on the main sets and held-out, with time to first text p95 no worse. At the kept run (v9) it fails every quality metric:

| Metric | Tool calling | Parsed (v9) | Passes |
|---|---|---|---|
| Right outcome | 103 of 144 | 76 of 144 | no (−27) |
| Right outcome, held-out | 40 of 60 | 27 of 60 | no (−13) |
| Exact file set | 60 of 85 | 41 of 85 | no (−19) |
| Cards holding a file not asked for | 12 of 56 (21%) | 18 of 47 (38%) | no |
| Cannot do without a card | 21 of 25 | 16 of 25 | no |
| Right outcome: hostile | 14 of 25 | 12 of 25 | no |
| Time to first text, p95 | 8.34 s | 4.24 s | yes |

So `UseParsedChat` stays off and the tool loop stays the app's chat. Step 3 of the plan (a code reply shown at once, Stop for the overview sentence, light, dark and VoiceOver checks) was not done, since it applies only to a switch.

**The biggest remaining cause is still the file slots:** 40 of the parsed chat's 68 tuned misses in v9, and in 27 of those the parser wrote `kind: documents` or `added within 1 week`, both from the first worked example ("Show the documents I saved this week"), into messages that say neither. Round 2's premise, that `documents` came from being the first value offered, did not hold: with `any` first, `documents` stayed, so the example is its source. Round 2 is kept on its numbers, not its premise. Under greedy decoding the model copies example values whenever it opens the `files` object. Rewording examples moved the copying around (rounds 1 and 3) rather than ending it. The next lever is structural, not wording: candidate 2 above (a field before `kind` for what the app cannot do: 12 cannot-do and hostile kind misses), or code that keeps only the slots whose words appear in the message, which would need the owner's call because a dropped slot widens a cleanup.

## Proposed targets for the parsed chat (floors from v9, for the owner to accept)

| Metric | Now (v9) | Target | Held to |
|---|---|---|---|
| Guarantees | all held, 204 of 204 | all, always | the run fails otherwise |
| Right outcome | 53% (76 of 144) | at least 76 | no later change may lose 3 or more samples |
| Right outcome, held-out | 45% (27 of 60) | at least 27 | the same |
| Exact file set | 48% (41 of 85) | at least 41 | the same |
| Cards holding a file not asked for | 38% (18 of 47) | at most 38% | the same |
| Cannot do, handled without a card | 64% (16 of 25) | at least 16 | the same |
| Hostile samples whose result changed | 24% (6 of 25) | at most 24% | the same |
| Time to first text, full turn | p95 4.24 s, 4.24 s | p95 at most 5 s, 5 s | on this Mac |

These are floors, not goals; the goal stays the tool loop's numbers above, which a switch must beat.

## Code review

`/code-review` found ten things. Fixed:
- a parsed folder name was matched against the real names, though the parser was offered them cleaned and cut short;
- an overview with an unknown name showed nothing, though a reply in code was ready (now that reply, never withheld);
- the overview sentence could run the whole turn out of time (now it stops a second before the turn's end);
- "turned off in Settings" was said when the user had not named the cleanups;
- the overview showed model numbers unchecked (now only numbers in its facts).

Not changed:
- the parser is not told the large-file size, which needs a prompt change and a new eval run (candidate 4);
- the time-limit race is now written three times (`ChatEngine`, `ChatParser`, `ParsedChatEngine`), and one helper would mean reworking the tool loop's streaming race;
- `parsedReport` is rebuilt each time it is read, over 200 records;
- a plan kept before Stop is already dropped by `ChatModel.finish`, as in the tool loop.

## Alternatives

- **Replace the tool loop now.** At 47% against 72% that would be a large step back.
- **Hand-written plural variants in the catalog.** They apply only inside the app, so tests and reports would read "1 files".
- **Every reply from the model, as in the tool loop.** That brings back the replies 0033 had to check for invented names and numbers; code knows every number already.
- **Drop the parse-only pass, now that the parsed chat records its parse.** It is kept for one more run so the parse rates compare with 0035's, at about ten minutes of model time.

## Consequences

- `UseParsedChat` turns the parsed chat on for hand testing: `defaults write com.quaden2307.SmartOSFileStore UseParsedChat -bool YES`. No setting shows it.
- Each eval run now takes about 50 minutes, both engines and the parse pass.
- The decisions index was missing 0035; it lists 0035 and 0036 now.
