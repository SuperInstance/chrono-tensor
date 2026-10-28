# CT-READINESS — chrono-tensor implementation-readiness audit

**Audited:** 2026-10-27, read-only. `SuperInstance/chrono-tensor@41e0ba3` (main, clean), all 9 markdown
files read; siblings read for overlap: `SuperInstance/quilt-engine@91a1b41` (code + tests + reports)
and `SuperInstance/beam-quilt@c6fd889` (SPEC, FOUNDATIONS, PROGRAM-MAP). Line references are to those
commits. This file is the only artifact; the repos were not modified.

**Verdict up front: ready after named decisions.** The serialization half (SPEC §1–§3, §5) is
implementable today with only reference-implementation freedom (field names, concrete encodings).
The wrap/downmix half — the part that makes chrono-tensor *chrono-tensor* rather than "another event
schema" — has one blocking hole (wrap before the full-fidelity window expires) and four smaller
unpinned semantics; a first slice that includes wrap/downmix cannot be written without inventing
them. The Kafka-vs-D4 conflict is resolved at the foundations layer (an explicit strike) but the
ruling has not been carried into SPEC.md. Nine decisions, phrased as questions, are listed in §5.

---

## 1. Spec completeness — where an implementer must guess

SPEC.md is genuinely tight on the event, serialization rules, track table, and producer
declarations — the checklist (SPEC.md:85-100) is mostly mechanical. The gaps cluster exactly where
the brief predicted: the time model, the ring buffer, and the downmix mechanics. The ring buffer
and scrubbing are not in SPEC.md at all (they live as four bullets in ARCHITECTURE.md §3), so
everything about them is invented by the implementer by default.

Sizes: **[line]** a missing constant/field-name/wording, fixable in a sentence · **[decision]** a
fork the author must rule on; blocks that area until ruled · **[note]** needs a paragraph of
design, not just a ruling.

### 1a. Time model

| # | Where | What is missing | Size |
|---|---|---|---|
| 1 | SPEC.md:11 | `tau` is "integer or fixed-point" — which, and at what scale if fixed-point? | decision |
| 2 | SPEC.md:30 | R3 declares "the tick epoch" but no units/resolution for ticks, and whether the epoch is a wall-clock stamp or boot-relative | decision |
| 3 | SPEC.md:26 | R1 orders by `tau` per track, but ties (equal tau on one track) are unaddressed, as is tau regression at append time — reject? flag on Track 7? accept out-of-order? | decision |
| 4 | SPEC.md:67,79 | D1 allows a window "in ticks or wall time" with no rule relating wall time to ticks; P1 declares "which clock `tau` counts" and nothing more (no discipline for skew/regression) | decision |
| 5 | SPEC.md:30 | Whether a new tick epoch forces a new segment (R3 implies yes; never stated) | line |

### 1b. Event and records

| # | Where | What is missing | Size |
|---|---|---|---|
| 6 | SPEC.md:18 | Event-id format (uuid / counter / (node, counter)); also E2 says stems reference "the ids they summarise by range" while D2 (SPEC.md:69) has stems carry the *source segment id* + tick range — id-range vs segment-id, which is it? | decision |
| 7 | SPEC.md:15 | `provenance` "record" — field names unpinned (node id, patch id, prior-event ids as bare list or typed refs?) | line |
| 8 | SPEC.md:16 | `cost` "record" — "compute ticks and bytes mandatory" but field names/units unpinned | line |
| 9 | SPEC.md:13-14 | `v` element and `theta` numeric type at reference fidelity (float32/64/arbitrary decimal?); R5 governs *declared* quantization, not the unquantized baseline | decision |
| 10 | SPEC.md:13 | Which tracks may be declared "stateless-marker tracks" (v length 0) — any, or a fixed set? | line |
| 11 | SPEC.md:71 | D3 protects events "marked notable by its producer" — **no E1 field carries notability.** The protection cannot be implemented as specified | decision |

### 1c. Segments

| # | Where | What is missing | Size |
|---|---|---|---|
| 12 | SPEC.md:30,79 | Segment lifecycle: what starts/ends a segment besides buffer wrap and a P1 declaration change ("changing it starts a new segment")? Fixed span? explicit seal? | decision |
| 13 | SPEC.md:69 | Segment ids are referenced by stems and headers but no rule assigns or guarantees their uniqueness | line |

### 1d. Ring buffer, wrap, downmix — the load-bearing gaps

| # | Where | What is missing | Size |
|---|---|---|---|
| 14 | ARCHITECTURE.md:49-57 | The ring buffer and scrubbing have **no SPEC rules at all** (capacity declared where? per node or per track? scrub API?), while ARCHITECTURE.md:97 lists the ring buffer as "settled". It is settled as a *discipline*, not as a behaviour contract | note |
| 15 | ARCHITECTURE.md:55 vs SPEC.md:67 | **The blocking hole.** ARCHITECTURE §3: on wrap the oldest segment is downmixed "first … before the raw segment is released" — mandatory. D1: a segment "may be downmixed only after it leaves the … full-fidelity window" — permission. If the buffer fills while the oldest segment is still *inside* the window: block the writer? force an early downmix that D1 forbids? grow? No answer exists anywhere in the repo | decision |
| 16 | SPEC.md:67,69 | The unit of downmixing: D1 speaks of segments, the wrap rule of segments, but nothing says segments are sized to the window or how window-based timing and wrap-based segmentation reconcile | decision (folds into 12/15) |
| 17 | SPEC.md:69 | Stem-as-event shape: one Track 14 event per segment (per-track breakdown in `v`) or one per (segment × track)? What are the stem event's own `v`, `theta`, `cost`? (The table row SPEC.md:55 puts "downmixed stems" on kappa 13 / Track 14; D2 says only the downmix tick is "its own Track 14 event") | decision |
| 18 | SPEC.md:69 | **"count of events by ending state"** — "ending state" is defined nowhere in this repo, and it collides with quilt-engine's unrelated `ending` (MUTATE/MOVE/COPY/PROJECT, quilt-engine `core/envelope.py:39-43`). The deadband ruling already prescribed the answer — Hold/HoldWatch/Act excursion tallies with start/duration/parameter context (chrono-tensor `FOUNDATIONS-APPLICATION.md:88-93`) — but that prescription was never written into SPEC.md | decision (apply the ruling) |
| 19 | SPEC.md:71 | D3's reverse-provenance check requires an index at downmix time, and says nothing about the *future* reference: an event written later whose provenance points at an already-downmixed id. Raw is gone; the stem keeps counts, not events. Legal? Must it reference the stem? Undefined | note |
| 20 | SPEC.md:75 | D5 stem-of-stems: "lists every stem it absorbs" is clear; what per-track statistics the coarse stem carries (recombined? recomputed?) is not | line |
| 21 | SPEC.md:69 | Who runs the summarizer and when (writer node on wrap? offline tool?) — the stem carries summarizer name/version but the trigger/actor is unspecified | decision (folds into 15/16) |
| 22 | SPEC.md:59,103 | T1 group-compliance ("content belongs to a different group than its kappa claims") is a judgment about content semantics the format deliberately does not interpret (ARCHITECTURE.md:15) — a validator can check form, not belonging; scope what T1 checking means | line |
| 23 | ARCHITECTURE.md:80 | Pre-ruling deadband wording still in a builder doc: "(in beam-quilt terms, the deadband: accept, refuse, or ask)" — close to the framing Casey's 2026-10-21 ruling rejected. FOUNDATIONS-APPLICATION.md:94-98 says this parenthetical "becomes" the Hold/HoldWatch/Act wording; the edit was never applied (commit cc118d0 touched only FOUNDATIONS-APPLICATION.md; ARCHITECTURE.md last changed in 83807ce) | line (but do it) |

### 1e. Serialization — acceptable freedom, named as such

| # | Where | What is missing | Size |
|---|---|---|---|
| 24 | SPEC.md §2, ROADMAP.md:7 | No concrete field-level encoding exists, even human-readable — SPEC §2 states rules *about* encodings. ROADMAP step 1 delegates "one human-readable encoding and one bit-packed encoding" to the build. This is ordinary reference-implementation freedom, but the reference encoding becomes normative-by-accident the moment two tools exist; it should be versioned in-repo as part of the deliverable | note |

**Summary:** ~10 one-liners, ~8 decisions, ~3 design notes. Decisions 15, 17, 18 (+11, 19) block the
wrap/downmix slice specifically; decisions 1–4, 6, 9 block only *naming* work on the serialization
slice and could be ruled in minutes.

---

## 2. Overlap with quilt-engine — what exists, what is new, what must not be built twice

### 2a. Already implemented in quilt-engine (v0.3, 85 green tests, stdlib only — V03-REPORT.md:94-98)

The active log/active ledger (beam-quilt SPEC.md:24-37, the v1.2 restatement) is real, working code:

| chrono-tensor concept | quilt-engine implementation |
|---|---|
| Dated readings ("per-observer tensor of dated readings", beam-quilt FOUNDATIONS.md:479-483, gap 1) | `Reading` — per-cell, `taken_at` dated (quilt-engine `core/state.py:88-110`); module docstring claims exactly this: "gap 1 … in its smallest honest form" (`core/state.py:6-7`) |
| Readings age / staleness | `Reading.age` / `Reading.is_stale` (`core/state.py:106-110`), tested (`tests/test_pair.py:74-75`) |
| Projection into the fog | `Projection` with horizon cap at 3× trend spacing and out-loud refusal (`core/state.py:51,54-157`); trend from the previous reading (`core/state.py:362-380`); `tests/test_projection.py` |
| Append-only local log, reloadable | JSONL file + in-memory lists, `StateStore._append_file`/`load` (`core/state.py:343-346,463-489`) — storage form explicitly "proposed", not settled (`core/state.py:32-34`; quilt-engine ARCHITECTURE.md:26) |
| Retention / P5 GC at a declared rate | `StateStore.gc` drops oldest readings beyond the declared keep (`core/state.py:447-459`) — **plain deletion, no summary, no stem** |
| Cost recorded, never defaulted | `LedgerEntry.cost` (`core/state.py:194`); envelope `cost_budget` (`core/envelope.py:109`) |
| Provenance slot | OTel/W3C-shaped `Provenance` (`core/envelope.py:59-101`) |
| After-the-fact readable crossings (C2) | wall-clock `at` on ledger entries (`core/state.py:196`); seam log with type/profile/pick/ending/cost + decision + projection audit (`seams/pair.py:240-255`) |
| Deadband outcomes chrono-tensor wants tallied | `Deadband` (band, yaw-time) with Hold/HoldWatch/Act and excursion timer (`seams/jev.py:112-125,144-147,421-438`) — implemented to Casey's ruling, and `JevPair.cross` already logs `decision.kind` (`seams/pair.py:249`) |

### 2b. Genuinely new in chrono-tensor — nothing here is built anywhere in the programme

- **The uniform 4D event** (tau, kappa, v, theta + provenance + cost, SPEC.md:7-16) as the single
  atom of the record. quilt-engine has *three* heterogeneous record kinds (reading/ledger/event,
  `core/state.py:159-171,204-222,282-297`).
- **The tick time model** — integer/fixed-point `tau`, declared epoch and clock source
  (SPEC.md:11,30,79). quilt-engine uses float `time.monotonic()` seconds implicitly
  (`core/state.py:100`), no epoch, no declared clock.
- **The 16-track typed allocation** with group rules T1–T3 (SPEC.md:40-63). quilt-engine's cells are
  free-form strings.
- **Segment headers and producer declarations** (R3, P1 — SPEC.md:30,79).
- **Encoding contracts**: time-first (R1), track-explicit (R2), lossless round-trip (R4), declared
  quantization (R5).
- **Downmixing D1–D5** — windowed lossy summarization, protected classes kept verbatim, stems as
  Track 14 events, pass counting. quilt-engine's `gc()` is the *contrast case*: it deletes. The
  entire honest-loss machinery is unimplemented anywhere.
- **The ring buffer with downmix-before-release on wrap + scrubbing** (ARCHITECTURE.md:49-57).
  quilt-engine's store is an unbounded list plus a file; there is no wrap, no playhead, no
  many-iterator reads. (Named, persistent tailers are assigned by the foundations to chrono-flight's
  side, with only a format-level consequence here — FOUNDATIONS-APPLICATION.md:49-57.)
- **Event identity across downmix** (E2) and corrections-as-referencing-events (E3).
- **The compliance validator** (SPEC.md §6) — no such checker exists.

### 2c. The build-twice risk, precisely stated

quilt-engine's StateStore JSONL is already an append-only, dated, cost-carrying, GC'd event log
serving P4/P5; chrono-tensor is chartered as "beam-quilt's time and logging layer … the record that
beam-quilt's SPEC already requires (P5 logs, C2 visible seams)" (chrono-tensor README.md:13,
ARCHITECTURE.md:85-88). Those two sentences describe overlapping artifacts. The programme's own
documents draw the distinction (working sovereign state vs shared fleet record; quilt-engine's
BUILD-BRIEF.md:32 explicitly defers "event-stream recording, replay, scrubbing" to
chrono-flight/chrono-tensor), but **no document states the integration direction**: does
StateStore's JSONL get *replaced by* chrono-tensor streams, *wrapped by* an emitter that also writes
chrono-tensor events, or *bridged* by an adapter? Note the adapter question has a spec tripwire:
P2 (SPEC.md:81) forbids retro-fitted guessed ticks, and quilt-engine's readings carry float
monotonic seconds whose epoch is arbitrary per boot — translating them is not guessing (the clock
was read at emission), but the epoch/scale rule (§1a, decisions 1–2) determines whether a lossless
translation exists. This is decision 8 in §5.

---

## 3. The known conflict — Kafka "rebuildable from the tail" vs D4

**Status: resolved at the foundations layer, by an explicit strike; not yet carried into the
normative spec. The consequential decision it forces is still open.**

The chain, with evidence:

1. **Origin:** beam-quilt FOUNDATIONS.md:59-63 pulls Kafka's log-compaction contract for
   chrono-tensor's downmixing — including "current state rebuildable from the tail alone"
   (FOUNDATIONS.md:62) — at a time when downmixing was "named but not specified".
2. **The strike:** chrono-tensor FOUNDATIONS-APPLICATION.md:40-45 rules the rebuild clause "does not
   hold here and must not be promised … Kafka's rebuild property is exactly what downmixing trades
   away. Any builder importing the compaction contract must strike this clause and say so." Conflict
   list item 2 (FOUNDATIONS-APPLICATION.md:122-125) names it "the one hard incompatibility in this
   repo's pull list". PROSE-ALIGNMENT-REPORT.md:126-130 confirms no normative doc repeats the
   refuted side.
3. **What is *not* resolved:**
   - SPEC.md contains no clause stating the no-tail-rebuild consequence. D4 (SPEC.md:73) is an
     honesty rule about *display* ("tools … must mark the range as summarized"); it does not tell a
     *reader* what the stream can and cannot reconstruct. An implementer of any consumer (validator,
     post-mortem tool) finds nothing to build against.
   - The companion adaptation — "latest-value-per-key … applies only to a reader reconstructing
     'state as of tick τ' per track … Adopt it as a *reader* rule, not a storage rule"
     (FOUNDATIONS-APPLICATION.md:37-39) — is tagged **PROPOSED** and lives only in the foundations
     note. It is not in SPEC.md.
4. **The decision it needs:** whether chrono-tensor owes a defined **state-as-of-tick-τ reader
   contract** (full-fidelity window verbatim + D3 survivors verbatim + stems as declared-lossy
   summaries, per track) or an explicit scope-out ("the stream is a record, not a state store;
   reconstruction is undefined"). The beam-quilt side makes this sharper, not easier: SPEC P5
   mandates GC at a declared rate (beam-quilt SPEC.md:32-37), and the programme's own shelf prior
   art (quilt-chrono's `stateAt` pure projection, beam-quilt FOUNDATIONS.md:446-448) is
   fold-the-log state derivation — i.e., the ecosystem will *want* the reader rule. Until it is
   ruled, the strike is a correct negative with no positive replacement. (Decision 9 in §5.)

Related, smaller, already-flagged-but-unfixed items in the same conflicts list: D1's uniform window
vs LTTng's per-channel policy (FOUNDATIONS-APPLICATION.md:115-121, "flagged, not resolved" — matters
only if per-track windows are ever wanted) and README.md:5's "can replay it" wording
(FOUNDATIONS-APPLICATION.md:126-131 — flagged, deliberately not edited).

---

## 4. First-slice proposal

ROADMAP step 1 (ROADMAP.md:5-11) as written is serialization + validator only. That is the right
*first half* but it does not prove the tensor model — and the SPEC's own compliance checklist
(SPEC.md:95-98) already includes the D-rules, so a step-1 validator cannot fully check a stream that
has never wrapped or been downmixed. **Proposal: widen step 1 to include the ring buffer and the
downmix executor** — the smallest build in which a stream can actually age, wrap, and lose history
honestly. Single process, in-memory, Python, stdlib only, `unittest` — matching quilt-engine's build
discipline so the programme's two reference libraries read alike.

**One measurable property to prove (the slice's acceptance claim):** after driving the buffer
through many wraps, (a) retained raw events never exceed the declared full-fidelity window, while
(b) every D3-protected event survives byte-identical, and (c) every stem's per-track count, tick
range, and theta min/max/mean equal an independent recount over the raw events captured before
release. That single property test exercises D1, D2, D3, D4's premise, E2 id continuity, and the
wrap rule simultaneously.

**Files (≈1,400–1,800 lines total):**

| File | Contents | ~lines |
|---|---|---|
| `chrono_tensor/event.py` | E1 event, id minting, provenance/cost records, E3 correction helper | 250 |
| `chrono_tensor/segment.py` | R3 header, P1 declaration, segment lifecycle | 150 |
| `chrono_tensor/encoding.py` | human-readable reference encoding (tau-first), header serialization | 250 |
| `chrono_tensor/packed.py` | bit-packed encoding; R4 round-trip vs the readable form (deferrable to slice 1b if decisions 1/9 linger) | 200 |
| `chrono_tensor/buffer.py` | per-track ring, append, wrap trigger, ranged scrub reads (tick/track/mute) | 250 |
| `chrono_tensor/downmix.py` | D1–D5 executor: stem build (D2), protection (D3) incl. reverse-provenance index, Track 14 stem events, D5 pass counting | 250 |
| `chrono_tensor/validator.py` | SPEC §6 checklist as mechanical checks | 200 |
| `tests/` | below | 500–700 |

**Test list:**

1. E1 completeness and round-trip; `cost` zero is written, never defaulted (SPEC.md:16).
2. R1/R2: tau first in every encoding; per-track tick order; concatenation preserves kappa.
3. R4 property test: packed ↔ field-level identity over a randomized corpus.
4. R5: undeclared quantization flagged by the validator; declared scale round-trips.
5. Wrap property test (the acceptance claim above), incl. stems on kappa 13 with summarizer
   name/version and source range (D2).
6. D1: nothing inside the window is ever downmixed — *this test encodes decision 15 and cannot be
   written until it is ruled* (expected shapes: writer blocks, or early-downmix-with-recorded-
   exception, or window ≥ capacity is declared mandatory).
7. E2: no id reuse across downmix; D5: a second-pass stem lists every absorbed stem; pass count
   queryable.
8. E3/D3 interplay: a correction referencing an already-downmixed event — *expected to fail or
   xfail; encodes decision 5/§1d#19 and documents the ruled semantics once made*.
9. T3: Track 7 events without references rejected; with references accepted.
10. Validator: a synthetic compliant stream passes all §6 items; each of ~8 mutated streams fails
    exactly the right item.
11. Deadband-ruling tallies if decision 3 is ruled: an injected excursion sequence produces
    Hold/HoldWatch/Act tallies in the stem with band/yaw-time context (FOUNDATIONS-APPLICATION.md:88-93).

**What it must NOT try to be:** no bus/transport/multi-process (ROADMAP step 2); no cross-node merge
or tick alignment (ARCHITECTURE.md:104 scopes this out); no UI, playhead visualization, or named
tailers (chrono-flight's, per FOUNDATIONS-APPLICATION.md:55-57); no replay/re-simulation — the
property tested is D2/D3 fidelity of the *record*, never re-running the system (README.md:36,
ARCHITECTURE.md:102); no lattice routing or physics vocabulary (ROADMAP.md:38-40); **no
re-implementation of staleness, trend, or projection — those are quilt-engine's
(`core/state.py:88-157`) and are done**; and no quilt-engine integration beyond one direction-
agnostic emitter stub until decision 8 is ruled.

**Honest cost:** one focused build session for a builder familiar with quilt-engine's style; the
open questions above (decisions 1–5, 8–9) are the only reason it is not "start today". If the
programme prefers the doc as written, the narrow serialization slice can start immediately and the
buffer/downmix files land as "step 1b" behind decisions 15/17/18.

---

## 5. Verdict

**Ready after named decisions.** Not "not yet": the format's settled core is real and unusually
well-scoped against its own ideation, the foundations pass did its job, and the sibling exists to
prevent redundant building. Not "ready now": the wrap/downmix semantics — the format's differentiating
claim — have a blocking hole and four unpinned rules, and one ruled change (the deadband tallies)
has not been applied to the normative docs.

The named decisions, as questions for the author:

1. **Wrap before window (blocking):** when the ring buffer fills while the oldest segment is still
   inside the full-fidelity window, what happens — block the writer, downmix early with a recorded
   exception to D1, or require capacity ≥ window so the case cannot arise?
2. **Stem shape:** is a stem one Track 14 (kappa 13) event per segment with per-track breakdown, or
   one event per (segment × track) — and what are that event's own `v`, `theta`, and `cost`?
3. **D2 tallies:** adopt the deadband ruling's Hold/HoldWatch/Act excursion tallies (with
   start/duration/band/yaw-time context) into SPEC D2, replacing the undefined "ending state" —
   and apply the same ruling's replacement wording to ARCHITECTURE.md:80's "accept, refuse, or ask"?
4. **Notability:** which E1 mechanism marks an event "notable" so D3 can protect it?
5. **Provenance into the loss:** may a later event's provenance reference an already-downmixed
   event id, and if so what does the reader receive — the stem, an error, or a Track 7 flag?
6. **tau:** integer or fixed-point, at what resolution; are equal-tau events and tau regressions
   legal on a track, and what does the writer do with them?
7. **Segments:** what starts and ends a segment besides wrap and a producer-declaration change, and
   what mints segment ids?
8. **quilt-engine integration:** is StateStore's JSONL to be replaced by, wrapped by, or bridged to
   chrono-tensor streams — and which side is the first consumer (quilt-engine emitting chrono-tensor
   seam events, or chrono-tensor ingesting JSONL)?
9. **The Kafka strike's positive half:** does SPEC adopt an explicit no-tail-rebuild rule plus a
   defined state-as-of-tick-τ reader contract (verbatim window + D3 survivors + declared-lossy
   stems), or an explicit scope-out of reconstruction altogether?

*Method note:* every load-bearing statement above was checked against the named files and lines at
the commits given in the header; the git history of ARCHITECTURE.md/SPEC.md (last modified in
83807ce, before the deadband ruling landed in cc118d0) is the evidence for §1d#23.
