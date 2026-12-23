# Posting a confirmed review to GitHub via `gh`

Read only in `my-review` Phase 5 after the user explicitly confirms posting to a GitHub PR.
Keep every upstream comment, reply, and review summary in **English** and **short** — no essays, no multi-paragraph recaps, no emoji.
Adapt tone to external contributors vs internal members, and ping the counterpart on every upstream response.

## 1. Pre-flight verification

1. **Check live PR state, head SHA, and author association:**
   ```bash
   gh api repos/<owner>/<repo>/pulls/<n> --jq '{state, merged, head_sha: .head.sha, author: .user.login, author_type: .user.type, author_association, url: .html_url}'
   ```
   - If `state` is not `open` or `merged` is `true`, STOP and report it.
   - If `head_sha` differs from the reviewed `<head>` SHA, STOP and report the new head; NEVER attach comments from an older revision onto moved lines.
2. **Classify the PR author and check self-review constraint:**
   ```bash
   gh api user --jq .login
   ```
   - **Self-PR:** if the authenticated user equals `author`, GitHub rejects `APPROVE` and `REQUEST_CHANGES` with HTTP 422. Use `COMMENT`, inform the user, and skip self-pinging.
   - **Internal member:** `author_association` is `OWNER`, `MEMBER`, or `COLLABORATOR`.
   - **External contributor:** any other `author_association` (`CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, `FIRST_TIMER`, `NONE`, `MANNEQUIN`). If org membership is hidden or ambiguous, honor the user's Phase 5 confirmation.
3. **Deduplicate against active review threads:**
   Reuse Phase 1's collected thread inventory, or fetch current inline comments:
   ```bash
   gh api --paginate repos/<owner>/<repo>/pulls/<n>/comments --jq '.[] | {path, line, original_line, start_line, body}'
   ```
   Skip posting an inline comment if an unresolved thread already raises the same defect on the same `path` and overlapping line range; note the skip in the local report.

## 2. Validate diff hunks and partition findings

GitHub rejects the entire batch review with HTTP 422 if a single inline comment targets a line outside the PR diff hunks. Validate every selected finding before building the payload:

1. Fetch the PR file patches:
   ```bash
   gh api --paginate repos/<owner>/<repo>/pulls/<n>/files --jq '.[] | {filename, status, patch}'
   ```
   If GitHub omits `patch` on a large file, read its hunks from `gh pr diff <n> --repo <owner>/<repo>`.
2. Parse each file's `@@ -old_start,old_len +new_start,new_len @@` hunks to collect valid line numbers on `RIGHT` (added or context lines in the new file) and `LEFT` (deleted lines in the old file).
3. Partition each user-approved finding (`1..N` and `C1..Ck`):
   - **Inline eligible:** target `path` is in the PR diff AND its `line` (plus `start_line`, if multi-line, in the same hunk with `start_line < line`) exists in a diff hunk.
     - Single line on new/context code: `{"path": "...", "line": N, "side": "RIGHT", "body": "..."}`.
     - Multi-line in one hunk: `{"path": "...", "start_line": S, "start_side": "RIGHT", "line": E, "side": "RIGHT", "body": "..."}`.
     - Deleted line: `{"path": "...", "line": N, "side": "LEFT", "body": "..."}`.
   - **Summary-routed:** file-level notes, cross-file architectural issues, untouched callers (`d=1..3`), deleted files without targetable lines, or broad upgrade-compatibility risks. Include these concisely in the review `body` instead of `comments[]`.

## 3. Format concise English comments and summary

Follow `~/.agents/skills/my-workflow/references/writing-style.md` (short sentences, active voice, plain words).

### Audience tone and `@mention` ping (REQUIRED)

- **Ping on every upstream response:** open the review summary `body`, every standalone PR comment, and every thread reply with `@<author>` (or `@<reviewer>` when answering another reviewer's comment directly). Skip pinging when `author_type` is `Bot` or on a self-PR.
- **External contributor — polite and appreciative (still concise):** thank them for the contribution at the start and phrase requests respectfully ("Could you please...", "Please consider..."). Avoid terse or abrupt wording even when requesting changes.
  - With findings: `@<author> Thanks for the PR and contribution. Overall looks helpful — could you please check a few items below?`
  - Clean: `@<author> Thanks for the PR and contribution. Verified the changes and tests; looks good to me.`
- **Internal member — direct with brief confirmation:** add a short confirmation or acknowledgment of what was checked, then list concrete points directly without ceremonial fluff.
  - With findings: `@<author> Confirmed the main change — a few quick items to check below.`
  - Clean: `@<author> Confirmed the changes and tests. LGTM.`

### Inline comment template (2–4 short lines)

Keep phrasing polite for external contributors ("Please guard..." / "Could you handle...") and direct for internal members ("Guard..." / "Confirm..."). If posting a standalone thread reply outside the atomic review, lead with `@<author>` (or `@<reviewer>`).

```markdown
**[High · Boundary]** `<symbol>` divides by zero when `items` is empty, crashing the worker.
Fix: guard `len(items) == 0` and return early.
```

If an unambiguous drop-in replacement applies to the exact anchored line range, append one compact GitHub suggestion block:

````markdown
```suggestion
if len(items) == 0 {
    return 0, nil
}
```
````

For an inline upgrade-compatibility finding, prefix with `**[Upgrade Compat]**` so readers spot it immediately.

### Review summary `body` template (short and scannable)

Include only non-empty sections. Do not repeat full inline comment prose in the summary.

```markdown
@<author> <Audience-appropriate opening (polite thanks for external, brief confirmation for internal).>

**Summary:** <1-2 short sentences: what the PR does and whether the approach is sound.>

**Highlights:**
- <1-3 short bullets; omit section if none.>

**Unresolved Gaps / Impact:**
- <Short bullets on blast radius, missing cases, or prior-review regressions; omit if none.>

**Upgrade Compatibility:**
- [C1] `path/to/file:L10` — <1-sentence upgrade risk and mitigation; omit section if none.>

**Additional Findings (not inline):**
- **[High · Logic]** `path/to/caller:L24` — <1-sentence defect and smallest fix; omit section if all selected findings posted inline.>
```

If posting a clean approval or comment with zero findings, open with the `@<author>` line above plus 1–2 short sentences covering what was verified and any `Not checked` caveat.

## 4. Guard against accidental issue closure

GitHub auto-closes linked issues on `close|fix|resolve #N` and ignores negation ("does not fix #12" still closes `#12`). Scan the summary `body` and every inline comment `body` before posting:

```bash
grep -icE '(close[sd]?|fix(e[sd])?|resolve[sd]?)[[:space:]]+#[0-9]' <<<"$text" || true
```

Require output `0` on every body (`grep` exits 1 when the count is 0). Rephrase any match to a non-closing verb (`addresses #12`, `relates to #12`) or remove `#`.

## 5. Submit atomically and verify

1. Write the JSON payload to a unique file in the host's scratch directory (never inside the tracked repository):
   ```json
   {
     "commit_id": "<head_sha>",
     "event": "COMMENT",
     "body": "@<author> ...",
     "comments": [
       {
         "path": "path/to/file.go",
         "line": 42,
         "side": "RIGHT",
         "body": "**[High · Boundary]** ..."
       }
     ]
   }
   ```
   - ALWAYS set `event` explicitly (`COMMENT`, `REQUEST_CHANGES`, or `APPROVE`). Omitting `event` creates a `PENDING` draft invisible to everyone else.
   - If more than 50 inline comments are selected, send the summary with the first 50 and remaining inline comments in follow-up batches of at most 50 with `"event": "COMMENT"`.
2. Submit with `gh api`:
   ```bash
   gh api repos/<owner>/<repo>/pulls/<n>/reviews --method POST --input "<scratch>/review-payload.json"
   ```
   If GitHub returns HTTP 422 on an unexpected line anchor, inspect the error, move the offending item into the summary `body`, and resubmit once after confirming no partial review landed (`gh api repos/<owner>/<repo>/pulls/<n>/reviews`).
3. Verify the API response:
   - Confirm `state` is not `PENDING`.
   - Report the published review `html_url` and exact counts back to the user: inline comments posted, findings placed in summary, and duplicates skipped.
