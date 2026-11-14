Verify that the most recently written notes file, `.history/` entry, and `.index/sessions/<slug>/` directory conform to every rule in CLAUDE.md. Report each violation specifically — quote the offending text and cite the rule it breaks. No scripts — every check here is `Read`/`Grep`/`Glob` against the actual files, per `.index/schema.yml` and `.history/schema.yml`.

Your prompt should already include the write agent's report: every file it wrote/edited/removed, with paths. Use that to know what changed and where — don't re-derive it by globbing the whole `.index/`/`.history/` tree. Spot-check with targeted `Grep`/`Glob` calls (e.g. `grep -l 'title: "<Title>"' .index/sessions/*/meta.yml`, `grep -rl "<Title>" .index/sessions/*/prerequisites.yml`) rather than reading everything.

## What to check

**Exercise directory (never skip — this is also where "Hard constraints" violations hide):**

1. Every manifest/kind config/kubeadm configuration/node-preparation script reads as genuinely written from scratch — flag anything that looks like copied tutorial YAML, a vendored chart, or generator output (`kubectl create ... -o yaml`, `kubeadm config print`) dropped in wholesale rather than hand-written. An official upstream component installed as infrastructure from its pinned release is fine unless configuring it was the exercise's own topic (see CLAUDE.md's "Hard constraints").
2. No plaintext secret (a password, an API token, a private key, a real credential in a Secret's base64 `data`) and no kubeconfig, certificate, bootstrap token or service-account token anywhere in the exercise directory or anywhere else tracked — flag immediately if found, regardless of any other check's outcome. A real credential belongs only in an environment variable supplied at invocation time, never in a tracked file; a throwaway value for a throwaway cluster passes only if the notes file names it as such.
3. Cluster verification was actually done — the write agent's report (or the notes file's Observable behavior section) states explicitly that a stated-in-advance expected state was checked field-by-field against the real objects, every manifest passed `kubectl apply --dry-run=server` against that cluster with only served APIs, the failure path was deliberately triggered and checked, and convergence was confirmed twice (unchanged re-apply, and once more from nothing) — not just "it was Running."
4. Every claim about a node was checked on the node itself (CLAUDE.md's "Cluster verification discipline" item 5), and any claim about something kind fakes (a real node's size, reboot, kernel, runtime or CNI install) was verified on `qemu-kubeadm`, not assumed from a `kind-local` result.

**Notes file** (skip entirely if this was a review session with no notes file — confirm that's actually why it's absent):

1. **Section order.** `# Title`, `## Overview`, bespoke theory/mechanism sections (any names), `## Observable behavior`, `## Internal mechanism`, `## Design rationale`, `## Edge cases` (optional), `## Worked example`. Flag missing/out-of-order/forbidden sections (`## Depends on`, `## Unlocks`).
2. **Prose only.** No bullets/numbered lists anywhere, including the worked example. Flag any `-`, `*`, `1.` list markers.
3. **Math formatting.** All math in `$$...$$` on its own line (rare here — only flag if one actually appears and is formatted wrong).
4. **Formula framing.** Every `$$` block needs a preceding sentence (why) and a following sentence (what it means). Flag any missing either.
5. **Paragraph length.** Flag standalone one-sentence paragraphs not attached to a neighbor.
6. **Word count.** `wc -w`, and quote the exact number in your report. Flag if outside 600–1400 (1401 counts) unless Overview or Design rationale explicitly invokes one of CLAUDE.md's two documented exceptions (synthesis of several prior concepts → longer; thin retarget to the other target environment → shorter) and the session actually fits it. A justification naming any other reason is itself a violation.
7. **Worked example.** Non-trivial (not degenerate), mentally verifiable under a minute, entirely prose (no bulleted trace), a concrete real change traced through the components to the cluster's resulting state.
7a. **Version named.** The Overview names the target, the Kubernetes version and node image/OS actually used; a point where the audio series' 2022 book diverges from what was observed, if the session touched one, is stated as such.
8. **Citation vs. re-derivation.** A concept covered in a prior session's notes must be cited by filename, not re-derived. Flag any full re-derivation of a previously-covered result.
9. **No personal data.** Flag names, emails, or other personal information.

**`.history/` entry:**

1. **Placement and naming.** File exists at exactly `.history/<YYYY-MM>/<YYYY-MM-DD>-<slug>.yml`; its own `date:` field matches the filename's date; its own `title:` field, run through `.index/schema.yml`'s `slug_algorithm`, matches the filename's slug. Flag any mismatch.
2. **Schema completeness.** `date`, `title`, `session` block with every fixed field present: `file`, `target`, `status`, `attempted`, `explored`, `tried`, `corrections`, `bugs_found`, `completed`, `not_completed`, `open_questions`, `notes`. Flag any missing field, even when empty.
3. **Empty-field convention.** Empty = exactly `—`, never an empty list, never omitted. Flag any list mixing `—` with real entries, and flag `bugs_found`/`file`/`target` not `—` on a review entry (no new code, no new defects possible, no exercise directory).
4. **Target consistency.** `target` is `kind-local` or `qemu-kubeadm` and matches the directory prefix of `file`.
5. **No `Depends on`/`Unlocks`.** Flag any such field or resemblance anywhere — belongs solely in `.index/`.
6. **No mechanism exposition.** Flag any full controller/scheduler/networking-mechanism description or correctness argument (belongs in the notes file). A short factual reference naming a result ("Compared the observed EndpointSlice against the predicted set") is fine; reproducing the derivation is not.
7. **No personal/psychological content.** Flag personal info, personality description, psychological interpretation, inferred learning style, subjective judgment of intelligence/ability/motivation/behavior. `corrections` must be factual before/after about an assumption or prediction, never an evaluation of the person.
8. **Field discipline.** Spot-check: `completed` items are observable outcomes, not vague ("understood X," "gained insight"); `not_completed` isn't silently empty when the session mentions deferred work; `open_questions` isn't populated with an invented "natural next step" that wasn't actually raised.
9. **No retrospective edits to other entries.** Confirm (via the write agent's file list, or `git status .history/` if needed) that no `.history/` file *other than* the one new entry was touched this close, unless it's one of the immutability-rule exceptions (factual error, formatting, filename/date correction, genuinely-omitted same-session item) — and that exception is explicitly stated in the write agent's report. A change for a newly-discovered dependency/reuse/future-target is a violation — belongs in `.index/` instead.

**`.index/` — consistency and incremental-update discipline:**

1. **Directory shape.** `ls .index/sessions/<slug>/` is exactly the 10 fixed files `.index/schema.yml` enumerates (`meta.yml`, `summary.txt`, and the 8 relationship lists), plus `cross_repo_links.yml` if and only if this session actually cited/bridged a sibling repo's concept — none missing, none extra beyond that one optional file (in particular, no `reuses_code` file should exist).
2. **New entry correctly classified.** `Read` each relationship file and verify it was classified honestly against CLAUDE.md's "Fast index (`.index/`)" tests, comparing against the sibling sessions it actually cites (`Read` those specific files, not the whole tree) — e.g. flag a `prerequisites.yml` entry that's really just chronology, or a harder pattern listed as prerequisite of a simpler one. Flag a missing cross-target `related_to` link if this session's title names a target already paired with an equivalent exercise on the other target.
3. **`prerequisites.yml`/`uses_concepts.yml` resolve.** For each title listed, `grep -l 'title: "<ref>"' .index/sessions/*/meta.yml` finds exactly one file.
4. **`concepts.yml`/`capabilities.yml` reachable.** For each tag, `grep -rl "<tag>" .index/sessions/*/concepts.yml` (or `capabilities.yml`) includes this session's directory.
5. **Date consistency.** `meta.yml`'s `date` matches the `.history/` entry's `date` exactly.
6. **`target` validity.** `meta.yml`'s `target` field is one of `kind-local | qemu-kubeadm` (or `—` for review), and matches the target implied by the `file` field's directory.
7. **`future_targets` resolved structurally.** If this session's own title was previously a `.index/future-targets/<slug>.yml` file, confirm it's now gone (`rm`'d) — can't be both a completed session and a future target. Flag any bare string flag baked into an identifier — that belongs in the future-target file's `status: not-completed` field.
8. **No unwarranted full re-derivation.** Confirm the write agent's report lists only the new session's own files plus any explicitly-justified touches — not a sweep implying every existing session was re-read or rewritten.
9. **Retrospective revisions reflected correctly, and only in `.index/`.** If an earlier session's file was revised, confirm the write agent's report states a specific reason tied to this new session's evidence, confirm only that one file changed (not a cascade), and confirm it was **not** mirrored into that session's `.history/` entry.
10. **`status` field discipline.** `meta.yml`'s `status` is exactly `demonstrated` or `retained` — flag anything else. A `retained` status is only ever legitimate as the direct result of a `.index/cold-runs/<slug>.yml` for that exact title resolving to `status: passed` this session; flag a `retained` status with no corresponding passed cold-run as a violation (a false "proof of competence," exactly the failure mode this whole mechanism exists to prevent).
11. **Retention-check discipline.** The write agent's report must state the retention-check decision explicitly, one way or the other (credited passed / credited failed / scheduled a new one / explicitly declined and why) — flag silence on this as a violation, never assume "no mention means no decision was needed." If a check was scheduled, confirm `.index/cold-runs/<slug>.yml` actually exists with a sensible `due_date` and `status: pending`. If one was credited, confirm it was edited (never deleted — see `.index/schema.yml`'s `cold_runs.lifecycle`) and that a `failed` outcome was *not* silently accompanied by a `retained` promotion.
12. **Cross-repo link honesty.** If `cross_repo_links.yml` exists, confirm its `evidence_status_there` is specific (`demonstrated`/`retained`), not assumed, and that the chosen `relationship` (`cites`/`bridges`) is actually justified by what's written in this session's own manifest/configuration work rather than just asserted — a `cites` relationship standing in for work that was actually redone from scratch anyway is a violation, not a harmless label.

Flag as a violation any of the above left stale or inconsistent.

## Output format

List each violation as: **[File] Rule violated — quoted offending text**. If none found, say so explicitly and give the notes file's word count (or state "review session, no notes file" if applicable).
