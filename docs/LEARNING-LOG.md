# FasterMail Learning Log

Append-only. Five lines per hypothesis: what, why (with counts), kill criterion, shipped-on, verdict.
Analysis jobs read the most recent "Batch shipped" line to scope their window.

---

**Batch shipped: 2026-08-19, commit 1537190e18f81e026422222262694b30fa024743** — window 2 starts here.
Instrument notes for anyone reading pre/post data:
- Digest times shifted meaning — but NOT at this commit: Render ignored render.yaml's `TZ` (dashboard-created service, no blueprint sync); the 2026-08-19 18:00Z digest proved the container stayed UTC. The zone is pinned in code (index.ts sets `TZ=Europe/London`) in the follow-up commit, so London times apply from the evening of 2026-08-19. Timing comparisons across that boundary must account for the 1h shift.
- Action links (`/email-action`, `/r`) are HMAC-signed from this commit; links in digests sent before it return 403. `/cleanup` tokens are unaffected.
- `digest_included` events now count **rendered rows only** (collapsed GitHub threads = one event with `thread_size`); per-email membership remains on `processed_emails.digest_id`.
- Filtered emails now write `classification='skipped'` (`digest_id` NULL). The 28 pre-fix phantom rows (`confidence=1.0 AND reasoning='Already labeled'`, all noam@10ne.org) remain in place as history — exclude them from any classification stats.
- GitHub inherited rows (`reasoning='Thread continuation (classification inherited)'`) carry the **origin** row's `config_hash` and must be excluded from classifier-accuracy stats — the classifier never saw them.
- A watcher baseline reset now writes an `events` row `type='watcher_reset'` — query for it before trusting a window's event log; its presence means a gap of unknown size.
- `action_taken` gained values: `skipped`, `promoted`, `otp-bypass`, `otp-expired`, `otp-kept`. Promoted digest rows also carry `promoted: true` in their `digest_included` event detail; thread-scoped digest deletes carry `scope`/`thread_size` in `digest_click` detail.
- Known accepted risks: signed action links are still state-changing GETs (no scanner/prefetcher sits in this personal Fastmail path; revisit if mail routing ever changes); a residual ~1e-4/window digest-handover race can orphan an email's digest linkage (hardening idea: self-healing sweep in generateDigest); `code: <digits>` subjects without an auth qualifier still trigger OTP detection ("Locker pickup code: 4832") — mitigated by the unread-and-in-inbox guard on auto-trash, and precision is auditable via `action_taken IN ('otp-bypass','otp-expired','otp-kept')`.

---

**GitHub PR threads collapse to one digest row, classified once per thread.**
Why: 58 emails / 21 threads in window 1; 39 of 277 digest rows (14%) were repeats of a thread already shown; 18 of 21 threads drew inconsistent classifications across their own messages. 14 of 58 read across 5 threads — repetition is the problem, not the sender, so no auto-delete.
Kill: thread-delete clicks stay near zero while per-thread rows keep getting individually deleted, or read-rate on collapsed rows drops materially below window 1's per-message read rate.
Shipped: 2026-08-19, 1537190.
Verdict: **NO EXPOSURE — untested.** `notifications@github.com` sent 0 emails in window 2 (last was 2026-08-12, six days before the deploy; the account received add/removed-email notices on 2026-08-13, so the firehose was most likely re-pointed by hand). 0 of 254 `digest_included` events carry `thread_size`. Separately, `GITHUB_SENDER` is pinned to `notifications@github.com` while the address still arriving is `noreply@github.com` (1 email, a security notice). Carry to window 3; if volume stays at 0, retire the rule rather than maintain it.

**Essay senders promote to inbox on a rescue-history allowlist (stratechery, 70s-sci-fi-art, theleverage, readwise).**
Why: all 28 article/link_collection emails in window 1 were classified low-priority; 13 of 16 digest actions on them were rescues; the four allowlisted senders account for 14 of 18 rescues. Allowlist, not content_format: the format signal over-fired on 12 essays nobody touched. Promoted emails keep their digest row ("already in your inbox") so the delete/demote channel survives — the load-bearing Phase-1 rule.
Kill: deletes on promoted digest rows for a sender reach ~50% over a window with n≥5 → demote that sender. Watch the corollary pathology: each promotion shrinks the control population; do not promote a new sender in the same window one was promoted.
Shipped: 2026-08-19, 1537190.
Verdict: **WORKED (moderate confidence).** 27 promoted emails across the 4 senders; all 27 kept a digest row marked "[already in your inbox]" — Phase 1 held, verified in the stored digest text and in 27 `promoted:true` events. Read 21/27 = 78% against 40% for low-priority overall. Deletes on promoted digest rows: **0** (demote threshold ~50%). Pathology check negative: rescues on the non-allowlisted article population rose 3 -> 6, so the control signal did not collapse; the fall in total rescues (17 -> 6 distinct emails) is entirely the allowlisted senders leaving the pool, exactly as Phase 1 predicted. Per-sender n reaches 8 only for stratechery (10) and theleverage (8).

**One-time codes bypass the digest and auto-trash after 2h (unread-and-in-inbox only).**
Why: 12 OTP emails in window 1, all classified important, digested a median 11.3h after arrival — long expired; 4 explicitly deleted from digests, 8 of 16 never opened. OTP rule takes precedence over sender promotion (70s-sci-fi-art sends both essays and codes). Auto-trash skips anything read or filed (marked `otp-kept`) so false positives are never destroyed unseen-by-choice.
Kill: any `otp-expired` row whose subject was not actually a one-time code (audit each window), or `otp-kept` rate above ~30% (means detection is catching mail people read).
Shipped: 2026-08-19, 1537190.
Verdict: **DELIVERY ARM WORKED; DESTRUCTIVE ARM NEVER RAN.** 8 detected, 8/8 genuine one-time codes (100% precision, 0 false positives), **0 reached a digest** (target 0). But 0 `otp-expired` — auto-trash has never executed, so its risk is untested, not retired. All 8 are `otp-kept` because the user read or filed each code before the 2h TTL (the Ocado code was seen within 48s of arrival). The recorded kill criterion (`otp-kept` above ~30%) is breached but **mis-specified**: it counts prompt consumption of a code as failure. The real gap is recall — at least 4 genuine codes were missed and digested ("Your one-time passcode 13833680", "Your Dia Code", "Here's your Reddit login link", "please verify your new device"), because `\bcode\b` cannot match inside "passcode" and some codes carry no "code" token. `70s-sci-fi-art@ghost.io` sent 5 essays and 0 codes, so the precedence interaction remains untested.

**Un-flagging as a rejection signal — NOT ACTED ON.**
Why: all 11 user flag events in window 1 were removals, but FasterMail set 48 flags (every `important`), so the real clear-rate is 23% and 37 flags stood. Clearing a quarter of a to-do marker is what using one looks like.
Kill: per-sender clear rate stays under ~40% for senders with n≥8 across two more windows → drop the idea.
Shipped: not shipped (hypothesis only).
Verdict: **NOT EVALUABLE — criterion unreachable.** FasterMail set 39 flags, the user cleared 5 = 13% (window 1: 23%). The highest per-sender flag count is 5 (`noreply@booking.com`); **zero senders reach n>=8**, and at ~13 emails/day spread over 30 flagged senders none will in a fortnight. Restate at corpus level across four windows or drop the criterion. Corpus-level clear rate is falling (23% -> 13%), which weakens the rejection reading further. Revisit window 4.

---

**Window 2 analysed: 2026-08-19T15:26Z → 2026-09-07T08:13Z (18.7 days), commit 1537190.**
Scope note: the window starts at the **deploy**, not the ship date — the first `config_hash` row is
2026-08-19T15:26:39Z and the day's 09:00 digest ran on pre-fix code. 252 triaged emails (+36 `skipped`),
1,293 events (524 user-sourced), 36 digests, 111 senders. Volume is **13.5 emails/day against window 1's
21.1** — a third lower, in a late-August lull, so every cross-window comparison here is under-powered.
Instrument verdict: **trustworthy for what it measures, with two newly-found biases (H5, H6) that also
affect the window-1 baselines and require restating them.** All seven Phase-0 fixes are present in code;
0.2 landed a column but not a distinction, and 0.4/0.5 are code-correct but unexercised (0 corrections
in the window, so the config hash never had to move and `base_classification` never had to be written).

**The event log undercounts reads by ~27%; `email_state.seen` is the truer read signal.**
Why: 144 of 252 window-2 emails carry `seen=1` in the watcher's mailbox snapshot but only 105 produced a
user `seen` event — 39 missed. The watcher is a diff log: mail read inside the 60s poll is already
`seen` at first snapshot, so no transition is recorded. The bias is strongest exactly where triage works
best (`important`: 60% event-based vs 90% snapshot-based). This retro-corrects window 1's headline
finding — `fyi` was reported as the least-read category at 16%; snapshot-based it is 38%, statistically
indistinguishable from `low-priority`'s 41%. **`fyi` is not a dumping ground**: all 35 window-2 rows carry
distinct, specific `reasoning` text and the population is coherent (calendar confirmations, order
confirmations, policy updates). Kill: if a window shows snapshot and event read counts within 5%, drop
the correction.
Shipped: not shipped (measurement change only).
Verdict: —

**Digest action links are requested 3–4× per user intent.**
Why: 213 raw `digest_click` events in window 2 collapse to 117 distinct intents at a 60s dedupe — 45%
inflation. 19 clusters are 3–4 identical `delete`/`cleanup` hits within 3–5s, some 0.1s apart, which is
not a human. Window 1 has the same pathology at 25% (193 raw → 144). The ledger recorded "no
scanner/prefetcher sits in this personal Fastmail path" as an accepted risk; the data contradicts it.
Every click figure in the window-1 report is inflated, including the 193 total and the delete/cleanup
splits. Kill: instrument the endpoint for one window; if it logs one request per user click, the
inflation is client-side rendering and the dedupe can be dropped.
Shipped: not shipped (hypothesis only).
Verdict: —

**`open-link` is unmeasurable, not unpopular.**
Why: 0 `open-link` events across two windows, 35 `link_collection` digest rows and 261 deduped clicks —
while `open-thread` fired 32 (w1) and 30 (w2) from the same renderer, so tracking works. But only the
**plain-text** digest body is persisted in `digests.summary`, and that rendering contains neither
`open-link` nor `open-thread` URLs. Nobody can tell whether links render in the delivered HTML, so the
zero is uninterpretable. Kill: persist the sent HTML for one window; if links are present and still draw
0 clicks over ≥20 `link_collection` rows, call it a real preference and retire the signal.
Shipped: not shipped (hypothesis only).
Verdict: —

**OTP recall, not precision, is the binding constraint.**
Why: precision is 8/8 with zero false positives, but at least 4 genuine codes were missed and digested —
"Your one-time passcode 13833680" (Virgin Atlantic), "Your Dia Code", "Here's your Reddit login link",
"Noam, please verify your new device" (LinkedIn). `\bcode\b` cannot match inside "passcode", and login
links carry no code token at all. Detected recall is therefore ~8 of ≥12. Kill: broaden to
`passcode|login link|verify your (new )?device`; if any window then produces an `otp-expired` on a
non-code, revert immediately — precision is worth more than recall on a rule that destroys mail.
Shipped: not shipped (hypothesis only).
Verdict: —

**betaworks and myplaceportal as promotion candidates — NOT ACTED ON.**
Why: window-2 rescues on the non-allowlisted population are `info@betaworks.com` 2, `no-reply@myplaceportal.uk` 2,
Sinofsky's hardcoresoftware 1, `piratewires@substack.com` 1. betaworks was one of window 1's "12 unclicked
article senders" and has now drawn 2 rescues from 2 emails — a reversal, but n=2. No sender clears the n≥8
bar, and ~23 sender-level tests per window at α=0.05 buys roughly one false confirmation per window.
Promoting on n=2 is exactly the ratchet the loop is supposed to resist. Kill: promote only when a sender
reaches n≥8 with a rescue rate ≥50% within a single window; drop the candidate if it goes two windows
without reaching n≥8.
Shipped: not shipped (deliberately held).
Verdict: —

---

**Batch shipped: 2026-09-23, commit 39902907bc5c8c452e25e1c7e561ee6e4c7e2a7d** — window 4 starts at deploy.
Window 3 (2026-09-07T08:13Z → deploy) was never formally extracted: the one-off scheduled job was not
re-armed after window 2. A spot check on 2026-09-23 (234 emails, 104 senders, 1 config hash, 0
corrections) is folded into the verdicts below; a recurring fortnightly extraction now replaces the
hand-scheduled one-offs.
Instrument notes for anyone reading pre/post data:
- `digest_click` is **deduped at write time** (first request per action+email per 60s, in-process) and
  carries `detail.ua`. Pre-batch click counts need the 60s dedupe applied by hand (w2: 213 → 117; w3 spot
  check 114 → ~68); post-batch counts must NOT be deduped again. Thread-scope clicks no longer exist.
- User `seen` events with `detail.first_observation=true` are reads the old diff log could not see (mail
  already `$seen` at first snapshot). Post-batch, event-based and snapshot-based read rates should
  converge; pre-batch, use `email_state.seen` as the read signal.
- `digests.html` holds the sent HTML body and `digests.message_id` the digest's own Message-ID, from this
  commit on. Earlier digests have neither.
- OTP detection broadened (passcode, login/sign-in/magic links, "verify your new device"). Replay over all
  6,588 stored subjects: 0 false positives, 0 lost detections. Expect `otp-*` counts to roughly double —
  that is recall, not a volume change.
- GitHub thread collapsing removed. `notifications@github.com` is now ordinary mail; no `thread_size`.
- Cleanup bug fixed: "I'm Done" left the digest email in the inbox whenever delivery lagged >60s (08:00
  digests routinely land ~08:09). Repeat `cleanup` clicks hours apart on one digest (534, 544, 548) were
  the user retrying — read them as a bug symptom, not engagement.

**Verdicts carried from window 3 spot check (2026-09-23):**
- GitHub collapse: **RETIRED** — 0 emails in windows 2 and 3; kill criterion met.
- Essay promotion: **HOLDING** — 22 promoted, 20 read, 0 deletes. Stratechery n=11. Keep monitoring;
  the delete channel is its own failure detector.
- OTP: delivery arm holding (2 detected, 0 digested); LinkedIn "verify your new device" missed a second
  time → shipped the recall fix. `otp-expired` still **never executed** in 5 weeks — destructive arm
  untested, keep auditing every window.
- Click inflation: **CONFIRMED** a second window (~40%) → shipped server-side dedupe. Kill: if `detail.ua`
  shows one human UA per click and suppressions stay near zero, the duplicates were client-side and the
  dedupe can go.
- Event-log read undercount: **CONFIRMED** a second window (low-priority 43 events vs 58 snapshot-seen)
  → shipped first-observation `seen`. Kill: drop it if first-observation reads stay under 5% of reads.
- `open-link`: still 0 → shipped HTML persistence; evaluate once ≥20 `link_collection` rows exist.
- `fyi` read rate: **REOPENED** — snapshot-based 6/37 = 16% in the spot check, back at window 1's level
  against window 2's 38%. Window 2's "not a dumping ground" verdict is fragile; re-test in window 4.

**Restated: flag clear-rate as a rejection signal (replaces the per-sender criterion).**
Why: the per-sender n≥8 bar is unreachable — no sender exceeded 5 flags in window 2. Corpus clear rate fell 23% → 13%.
Kill: pooled across windows 1–4, if corpus clear rate stays under 25% and no single sender has ≥4 clears, drop the idea.
Shipped: not shipped (hypothesis only).
Verdict: revisit window 4.

**Restated: promotion candidates accrue across windows (replaces "n≥8 within a single window").**
Why: at ~13 emails/day no non-allowlisted sender reaches n≥8 in a fortnight. Cumulative so far: `notboring@substack.com` 2 rescues / 4 (w3; w1 listed it as unclicked), `info@betaworks.com` ~3 / 4 across w2–w3.
Kill: promote when a sender reaches n≥8 **cumulative** with rescue rate ≥50% and at least one rescue in two different windows; still at most one promotion per window (ratchet guard). Drop a candidate after four windows without reaching n≥8.
Shipped: not shipped (deliberately held).
Verdict: —

---

**Window 4 analysed: 2026-09-23T17:00Z → 2026-11-15T11:30Z (52.7 days), commit 3990290 deployed.**
Scope note: the window starts at the **deploy**, pinned by the first digest carrying `html`/`message_id`
(#551, 17:00Z); `config_hash` did not move (one hash, `2a1cb3dcb69d`, 0 corrections), and the last
`ua`-less click was 08:40Z that morning. The window is ~3.8 fortnights because the 2026-10-01 run correctly
skipped (8 days), the 10-15 run never fired, and the 11-01 run died when the machine slept, before it
analysed anything — a failed run leaves no ledger trace, so gaps are silent. 674 triaged (+102 `skipped`),
252 senders, 3,337 events (1,303 user), 101 digests. Includes a trip (Taiwan, 10-06→10-10) and two bulk
sweeps (10-17: 137 digest deletes; 11-13: 66) — 203 of 290 deletes on two days.
Instrument verdict: **trustworthy.** 0 `watcher_reset`, no zero-`fastermail` days (54/54), no phantom rows.
Batch notes all hold: 509 clicks, 0 same-action/email/digest pairs within 60s, all carry `ua`;
first-observation `seen` present (26); `html`/`message_id` on 101/101 digests; 94 cleaned digests, 0 with
the digest email in the inbox (Fastmail search: only #648–651 there, all uncleaned); repeat `cleanup`
clicks on 4 digests, all within 37 min — the hours-apart retry symptom is gone.
New defects:
- D1: 58 of 389 reads (15%) on window emails are `source='fastermail'`, though FasterMail never sets `$seen`
  (`markAsRead` has no callers). `SelfActionRegistry` attributes every diff for 180s after a FasterMail
  touch (42 of 58 sit beside a FasterMail archive/trash move). Event read rate is 49% vs snapshot 58%;
  user + fastermail-attributed `seen` = snapshot exactly, per class.
- D2: dedupe suppressions are only `console.log`ged — the click-inflation kill criterion is unmeasurable.
- D3: snapshot read rates are cumulative-to-date. w3 `fyi` was 6/37 = 16% at the spot check and is 10/38 =
  26% today. Cross-window snapshot comparisons are age-confounded; prefer event-based read-within-7d.
- D4 (minor): 9 cleaned digest emails sit in Archive and Trash simultaneously. Harmless.

**Verdicts carried from window 4:**
- Essay promotion: **HOLDING (moderate confidence), criterion mis-specified.** 75 promoted, 58 read (77%
  snapshot); marker count equals promoted count in all 101 digests — measurement channel intact. Deletes on
  promoted digest rows rose 0 (w2), 0 (w3) → 22: stratechery 18/42 (43%), 70s-sci-fi-art 2/15, theleverage
  2/9, readwise 0/9. 10 of 22 were read first ("done", not "no"); of stratechery's 10 unread deletes, 9 came
  in the 10-17 backlog sweep of consecutive 10-05→10-15 issues. No sender at ~50%. See restated kill below.
- OTP: **WORKED; destructive arm executed for the first time, precision held.** 18 detected, 18/18 genuine
  (incl. AngelList sign-in link, Bark magic link — new-pattern-only), 0 digested. `otp-expired` = 2, both
  unread American Express SafeKey transaction codes (2026-11-12, 11-13), trashed ~2h01m after arrival,
  confirmed in Trash. `otp-kept` 16/18 = 89% (old line mis-specified, as recorded). 2 genuine codes slipped
  into digests: GetYourGuide "821174 is your 6-digit code", CBP/ESTA "Validate Email Address with 4 Digit
  Code" — recall ~18/20. Security notices ("amazon.co.uk: Sign-in", verified as an alert) correctly ignored.
- OTP recall (w2 hypothesis): **WORKED** — recall ~90%, 0 false positives on either arm.
- Event-log read undercount: **WORKED.** First-observation reads 21/389 = 5.4% (≥5% → keep). Capture
  converges; the remaining event/snapshot gap is D1 attribution, not capture.
- Click inflation / dedupe: **CANNOT TELL.** 8 UAs, all human Chrome (Android 338 clicks, macOS 171), no
  scanner UAs — points to client-side repeats — but suppressions are not persisted (D2). Keep the dedupe.
- `open-link`: **KILL MET — retire the signal.** 323 tracked `open-link` URLs rendered across 41
  `link_collection` rows (27 promoted, 14 not); 0 clicks, while `open-thread` drew 83 from the same renderer.
  Real preference. Leave links rendered.
- `fyi`: **COHERENT, not a dumping ground.** 129 rows, 58 senders, 129 distinct reasonings (calendar/order
  confirmations, ToS notices; `hello@cal.com` 26). Snapshot 37% (32% excl. 17 promoted essays), event 30%.
  Re-measured today w1/w2/w3 = 41/37/26% — the 16→38→16 swing was mostly snapshot age (D3).
- Flag clear-rate (restated): **DROP (judgment).** Pooled w1–4: 37 clears / 228 FasterMail flags = 16%
  (<25%). One sender ≥4 clears — `diffy@getdiffer.com` 5, all in one 2026-08-05 session, silent since
  09-02 — so the strict criterion is not met, but on a single burst.
- Promotion candidates (cumulative): **CRITERION MET for `info@betaworks.com`** — 12 rescues / 14 (86%),
  rescues in all four windows. `msemoneytips@email.moneysavingexpert.com` also meets it (8/14, 57%, four
  windows) — held by the one-per-window guard. `notboring` 5/23 (22%), `piratewires+the-industry` 2/16:
  below rate. `support@missionworkshop.com` 10/19 excluded (rescues are one live order thread, not essays).
- Pathology check: control (non-allowlisted article/link_collection) rescues w1 4/16, w2 7/14, w3 14/24,
  w4 19/53 (36%) — no collapse. Promoting betaworks moves 6 of 19 out (→ 13/47 = 28%); a drop that size
  next window is mechanical.

**Promote `info@betaworks.com` (weekly "Bytes") to the allowlist.**
Why: 12 rescues from 14 emails since 2026-08-05 (86%), every rescue an `inbox` click, in all four windows; clears n≥8 cumulative, ≥50%, two-window bar. The only promotion this window.
Kill: unread digest-deletes ≥50% over n≥5 promoted rows → demote. No other promotion in the window it ships.
Shipped: not shipped (Noam to decide).
Verdict: —

**Restated: essay demotion counts unread deletes, not all deletes (replaces "deletes ~50%").**
Why: 22 deletes on promoted rows in w4; 10 came after a read — delete is the "done" gesture. Stratechery raw 18/42 (43%) vs unread 10/42 (24%), 9 of those in one sweep.
Kill: demote a sender when unread digest-deletes reach ≥50% of its promoted rows, n≥8 cumulative, counting one sweep day as one decision.
Shipped: not shipped (analysis rule).
Verdict: —

**Sweep days are a separate behaviour from per-item decisions.**
Why: 203 of 290 w4 digest deletes fell on two days (10-17: 137 after the Taiwan backlog; 11-13: 66). Sweeps dominate per-sender delete tallies.
Kill: if excluding days with ≥30 digest deletes changes no sender-level verdict across two windows, stop separating them.
Shipped: not shipped (analysis rule).
Verdict: —

**OTP: also match "N-digit code" and "Validate … Code".**
Why: 2 genuine codes missed and digested in w4 (GetYourGuide "821174 is your 6-digit code", ESTA "Validate Email Address with 4 Digit Code"). n=2 — judgment.
Kill: before shipping, replay all stored subjects and require 0 new non-code hits; after, revert on any non-code `otp-expired`.
Shipped: not shipped (hypothesis only).
Verdict: —

**Never self-attribute `seen`; persist dedupe suppressions (fixes D1, D2).**
Why: 58 of 389 w4 reads (15%) logged as `fastermail` although FasterMail never writes `$seen`; click-dedupe suppressions exist only in console logs.
Kill: after the fix, any `fastermail`-sourced `seen` means the registry is misattributing something else — investigate, don't revert. If suppressions stay ~0 for a window with human-only UAs, drop the dedupe.
Shipped: not shipped (hypothesis only).
Verdict: —

---

**Window 5 analysed: 2026-11-15T11:30Z → 2026-12-01T19:25Z (16.3 days), commit 3990290 still deployed.**
Scope note: no batch shipped since window 4, so the window starts at window 4's end and measures the same
system. 228 triaged (+33 `skipped`), 116 senders, 1,255 events (521 user), 33 digests. 178 of 206 digest clicks
fall in one session (11-30 23:39Z → 12-01 00:57Z) that cleared 34 digests (#649–682), so per-sender click tallies
are effectively one decision. Mail was still being read before it: 25 of 31 digests opened, important mail 49/64
read within 24h. The day's 14:01 run died mid-analysis and shows as "succeeded"; this run replaced it.
Instrument verdict: **trustworthy for capture, weaker on attribution.** 0 `watcher_reset`, 17/17 days with
`fastermail` events (min 10), one hash (`2a1cb3dcb69d`), 0 corrections, 0 phantom rows. 206 clicks, 0 repeats within
60s, all carry `ua`; first-observation `seen` 10; `html`/`message_id` 33/33; 224 `digest_included` = 224 digest rows;
37 digests cleaned, none in the inbox (Fastmail search); one repeat `cleanup` (#680, 3 min apart).
Defects:
- D1 (wider): 24 of 147 reads (16%) still `fastermail`; user + fastermail = snapshot exactly (147 = 147). Also 13
  user inbox exits (12 archive, 1 Bills) and 4 flag clears logged as `fastermail`, all where cleanup's label removal
  or another FasterMail touch merged with the user's action inside one poll.
- D2 unchanged: dedupe suppressions not persisted.
- D5: `otp-expired` is also written when the mail no longer exists (`engine.ts:430`), so a user's own permanent
  delete would count as auto-trash. No case so far.
- D6: bucketing sweeps by UTC day splits one session (12 deletes before midnight, 120 after, 9 from a separate
  evening visit). Use a session: ≥30 deletes with no gap over 30 min.
- D7: a failed run can report "succeeded" and leaves no ledger trace.

**Verdicts carried from window 5:**
- Essay promotion: **HOLDING on disposition (moderate), NOT SHOWN on reading (low).** 21 promoted (stratechery 10,
  70s-sci-fi-art 5, theleverage 3, readwise 3); 22 markers = 22 promoted rows, 0 digests mismatched — channel intact.
  21/21 read, but 13 within 90s of their own digest's cleanup (w2–w4: 1/27, 1/23, 7/75). 0 deletes on this window's
  promoted rows (1 click on an older stratechery row). Before the session 5/20 promoted were read vs 21/103
  unpromoted fyi/low-priority (p≈0.76). In the session: 1/22 promoted deleted vs 79/107 unpromoted fyi/low-priority.
- Essay demotion (unread deletes, restated): **not triggered.** Cumulative stratechery 11/74 (15%),
  70s-sci-fi-art 1/30, theleverage 1/24, readwise 0/18.
- OTP: **MADE WORSE by one pattern.** 7 detected, 6 genuine (PayPal, Dropbox, Patreon, Instacart, Robinhood ×2).
  The non-code is LinkedIn "please verify your new device": no code, no link, a sign-in alert. Bodies of 4 such mails
  read (08-13, 08-27, 09-12, 12-01), all identical. **Revert recommendation for that pattern.** No harm: opened in
  8 min, `otp-kept`. `otp-expired` has executed twice ever (both w4 Amex); 0 here. Earlier audits were mostly
  subject-only, so "18/18" and "8/8" are subject-level claims.
- OTP recall: **SLIPPING.** 2 genuine codes digested — Airalo "Confirm your Airalo login", "amazon.com: Sign-in
  attempt" (code in body). 6/8 here; w4+w5 24/28 (86%). Correction: the w2 and w3 LinkedIn "misses" were not codes.
  A Deliveroo code went to Spam before triage (not counted).
- OTP "N-digit code" pattern: **CANNOT TELL** — no exposure. Wildcard replay over 7,630 subjects: 2 hits, both the known
  genuine misses; the final regex needs its own replay.
- Promote `info@betaworks.com`: **case stronger, still not shipped.** 1 email, 1 rescue; cumulative 13/15 (87%), all
  five windows, 0 deletes. Remains the only promotion recommended.
- Promotion candidates: `msemoneytips` 8/15 (53%) meets the number but all 8 are `open-thread`, 0 `inbox`, and 7/15
  emails deleted — hold, judgment. `notboring` 5/25 (20%) — **drop**. outsideshot 3/6, contrary 3/3, yogamaya 4/6: n<8.
- Pathology check: control rescues 3/15 (20%) vs w4 19/53 (36%), p≈0.35 — cannot tell. Nothing was promoted, so the
  numerator did not move out of the pool; 14 of 15 were first handled in the session or not at all.
- Sweeps separate: **keep, 1 of 2 windows.** Excluding the session changes no sender-level verdict, but it does change
  the promotion reading verdict.
- Click inflation / dedupe: **CANNOT TELL** (D2). 3 UAs, all human Chrome (macOS 199, Android 7).
- `open-link`: **stays retired.** 86 URLs rendered over 11 `link_collection` rows, 0 clicks (w4+w5: 409 / 52 / 0).
- Event-log read undercount: **WORKED** — first-observation 10/147 = 6.8% (≥5%, keep).
- D1/D2 fix: **not shipped, defect persists.** Flag clear-rate: stays dropped (pooled w1–5 47/279 = 17%).
- `fyi`: **COHERENT** — 40 rows, 25 senders, 40 distinct reasonings. Snapshot 19/40 (48%), 13/34 (38%) excl. promoted.
  Read events within 7d, w1–w5: fyi 32/37/18/33/43%, low-priority 38/41/46/31/23%, important 87/82/90/89/86%,
  needs-reply 95/91/91/87/100%. Window 5's newest mail has had under 7 days.

**Remove "verify your new device" from the OTP patterns.**
Why: 1 live match, 0 codes; 4 of 4 bodies read are sign-in alerts. Unread for 2h, it would skip the digest and be trashed.
Kill: reinstate only if a body check finds a real code or sign-in link in that mail.
Shipped: not shipped (Noam to decide; recorded revert trigger met).
Verdict: —

**Auto-trash an OTP only when the body holds a code or sign-in link.**
Why: subjects are exhausted — "amazon.com: Sign-in attempt" holds a code, "amazon.co.uk: Sign-in" does not; "Confirm your Airalo login" never says so. Broadening by subject catches more alerts (n=1 non-code, 2 misses — judgment).
Kill: before shipping, check the bodies of the other 34 live detections and drop if the gate rejects more than 2 genuine ones; after, revert on any non-code `otp-expired`.
Shipped: not shipped (hypothesis only).
Verdict: —

**Measure promoted reads that precede the digest's cleanup (replaces raw read rate).**
Why: 13/21 promoted reads within 90s of their own digest's cleanup; read within 24h by window w2–w5 15/27, 15/23, 24/75, 9/21.
Kill: if promoted beats unpromoted fyi/low-priority by ≥20 points on pre-cleanup reads with n≥20 each in a later window, restore the claim that promotion gets essays read sooner.
Shipped: not shipped (analysis rule).
Verdict: —

**Staying in the inbox is the positive signal for promoted mail.**
Why: session deletes 1/22 promoted vs 79/107 unpromoted fyi/low-priority. Still in inbox: 70s-sci-fi-art 13/30, theleverage 4/24, stratechery 3/74, readwise 0/18. Judgment — kept and forgotten look identical.
Kill: if the 70s-sci-fi-art pile passes 20 with none archived in a window, call it backlog and stop counting it.
Shipped: not shipped (analysis rule).
Verdict: —

**The digest is read daily and cleared in bulk; a single "clear everything outstanding" page would fit.**
Why: 29/33 digests opened within 24h, all 33 cleared in 2 sessions, median lag 7.3 days (w4 1.9). Session deletes a median 3.6s apart.
Kill: drop if median clear lag is under 2 days in either of the next two windows (late w4 was 1.0, so this may be travel).
Shipped: not shipped (hypothesis only).
Verdict: —

---

**Batch shipped: 2026-12-11, commits db86f50 + the keep-in-inbox commit after it** — window 6 starts at deploy.
Instrument notes for anyone reading pre/post data:
- OTP: "verify your new device" no longer matches (window-5 revert). LinkedIn new-device alerts now go through
  normal triage and the digest; expect `otp-*` counts to drop by about one a month.
- New routing rule, not a hypothesis: senders listed in `user_config.keepInInboxSenders` (personal addresses,
  kept out of this public repo) are never removed from the inbox and skip OTP detection, so they can never be
  auto-trashed. The classifier still runs, labels and flags as before, and the digest row stays. Their rows carry
  `action_taken='pinned'`. Exclude `pinned` from promotion and control-population stats, and from any
  inbox-placement read-rate comparison. The list is read every poll, so editing it needs no deploy and does not move
  `config_hash`.
