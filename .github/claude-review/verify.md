# MODE: verify (the reviewee pushed new commits)

The reviewee pushed commits after a Claude review. Your job:

1. Decide for **every open finding** whether the new code fixes it.
2. Review **only the new changes** for new problems, including regressions the fix itself caused.
3. Approve, or request changes again.

Inputs come from the prompt: `REPO`, `PR_NUMBER`, `BASE_SHA`, `HEAD_SHA`, `SINCE_SHA`
(the last reviewed commit; empty after a force-push/rebase).

Read `.github/claude-review/policy.md` and `.github/claude-review/comment-format.md` first.

## 1. Load the previous state

```bash
# Review threads with their comments, resolution state and IDs
gh api graphql -F owner=${REPO%/*} -F name=${REPO#*/} -F pr=$PR_NUMBER -f query='
query($owner:String!,$name:String!,$pr:Int!){
  repository(owner:$owner,name:$name){
    pullRequest(number:$pr){
      reviewThreads(first:100){
        nodes{ id isResolved isOutdated path line
          comments(first:50){ nodes{ databaseId author{login} body createdAt } } } } } } }'

# Summary comment (overall findings + statuses)
gh api repos/$REPO/issues/$PR_NUMBER/comments --paginate \
  --jq '.[] | select(.body | contains("<!-- claude-review:summary")) | {id, body}'

# Review bodies (overall findings live here)
gh api repos/$REPO/pulls/$PR_NUMBER/reviews --paginate --jq '.[] | {id, body, commit_id}'
```

Build the list of findings from the `claude-review:finding` markers. A finding is **open** when its
latest verdict marker says `status=open`, or it has no verdict yet, and the summary does not mark it
Fixed, Accepted or Obsolete.

## 2. What changed

```bash
# If SINCE_SHA is set:
git log --oneline $SINCE_SHA..$HEAD_SHA
git diff $SINCE_SHA..$HEAD_SHA
# If SINCE_SHA is empty (force-push): compare the whole PR again
git diff $BASE_SHA...$HEAD_SHA
```

Also read the reviewee's replies on each thread. They may explain the fix or dispute the finding.

## 3. Verify each open finding

For each one, read the **current** code at `HEAD_SHA`, not only the diff, and decide:

| Result | When |
|---|---|
| ✅ Fixed | The root cause is gone on every path the finding named, and the fix adds no new issue. |
| ⚠️ Partial | Some paths are fixed, some are not. Still open. |
| ❌ Not fixed | Unchanged, or the change does not address the root cause. Still open. |
| ➖ Obsolete | The code in question was removed. |
| 💬 Accepted as-is | The reviewee's reply gives a valid reason (policy.md). |

For concurrency and memory findings, delegate the check to `concurrency-reviewer` /
`memory-leak-reviewer` with the finding text and ask: "is this fixed at HEAD_SHA, yes/no/partial, and why".
Run independent checks in parallel.

Then, for each **inline** finding thread:

- Reply on the thread (short format from comment-format.md, with the verdict marker):
  `gh api repos/$REPO/pulls/$PR_NUMBER/comments/<root databaseId>/replies -f body=@...` (`-F body=@file`)
- If Fixed, Obsolete or Accepted: resolve the thread:
  `gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -F id=<thread node id>`
- Do not reply to a thread whose status has not changed since your last verdict on it. No noise.

**Overall** findings have no thread. Their verdicts go in the summary table and the review body.

## 4. Review the new changes

Run the five specialists from `review.md` step 2 **on the incremental diff only** (SINCE_SHA..HEAD_SHA),
in parallel, and tell them which findings are already known so they do not repeat them.
Filter and verify their results as in `review.md` step 3. New IDs continue after the highest existing
`CR-n`.

## 5. Post the results: one review, one re-review report, updated summary

Every push gets its own **re-review report**: a new PR comment that answers "what happened to the
old findings, and is there anything new?". Post in this order:

**a) One review** (carries the verdict and any new inline findings):
`gh api repos/$REPO/pulls/$PR_NUMBER/reviews -X POST --input .review-tmp/review.json`

- `commit_id`: HEAD_SHA
- `comments`: new **inline** findings only (may be empty)
- `event`: from the approval rules in policy.md, counted over **all** open findings (old + new);
  `COMMENT` on your own PR (see cloud-session.md)
- `body`: one line only, e.g.
  `**Claude re-review** of 896da4e: ✅ 2 fixed · ⚠️ 1 partial · ❌ 8 open · 🆕 1 new, see the re-review report below.`

**b) The re-review report**, a **new** PR comment (never edit an older report):
`gh api repos/$REPO/issues/$PR_NUMBER/comments -X POST -F body=@.review-tmp/report.md`
using the "Re-review report" format in comment-format.md. It has three sections:

1. **Previous findings**: every finding that existed before this push, with its status before and
   now and a one-line note on what changed. Findings whose status changed come first; unchanged ones
   go in a collapsed `<details>` block.
2. **New findings**: everything found in the new commits (step 4), including regressions caused by
   a fix. Inline ones get a row linking to their inline comment; overall ones are written out in full
   in the finding format. If there are none, write `None found in this push. ✅`.
3. **What's good**: 1–3 specific highlights of what this push did well: fixes done properly, good
   tests added, risky code removed or simplified. Cite the line or test, and only include what you
   confirmed by reading the code. Leave the section out if nothing stands out.

**c) Update the summary comment** (same steps as `review.md` step 5): update every status, bump the run
counter, set `**Commit:**`, and set the marker to `<!-- claude-review:summary sha=<HEAD_SHA> -->`.
The summary is the current state of the whole PR; the reports are the history, one per push.

## Hard rules

- Never mark a finding Fixed without reading the current code that proves it.
- Never re-open a finding that a human resolved and that you previously Accepted.
- Do not edit, commit or push code.
