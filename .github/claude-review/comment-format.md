# Comment format

Keep every comment short and simple. No filler and no restating the code. Praise appears only in the
"What's good" section of the re-review report, and must be specific there.

## Severity labels

| Label | Meaning |
|---|---|
| 🔴 **High** | Bug, data loss/corruption, race condition, memory leak, security hole, or a requirement not implemented. Blocks approval. |
| 🟠 **Medium** | Likely problem under load, edge case or in maintenance; clear design violation. Blocks approval. |
| 🟡 **Low** | Readability, naming, small cleanup. Never blocks approval. |

## Categories

`Code Quality` · `Requirements` · `Concurrency` · `Performance` · `Memory Leak`

## Finding comment (inline, or in the overall review body)

~~~markdown
**🔴 High · Concurrency · Check-then-act race on `versionCache`**

**Concern:** Two requests can both miss the cache and publish different versions for the same set.
**Violates:** Atomicity of compound actions (check-then-act)

**Fix:** Make the lookup and insert one atomic step.
```suggestion
return versionCache.computeIfAbsent(setId, this::loadVersion);
```

<sub>CR-3 · claude-review</sub>
<!-- claude-review:finding id=CR-3 severity=high category=concurrency -->
~~~

Rules:

1. **Header**: `**<emoji> <Severity> · <Category> · <Title>**`. The title has at most 8 words.
2. **Concern**: 1–2 sentences on *what* goes wrong and *when*. Be concrete (input, load, sequence).
3. **Violates**: only if a named concept, principle or rule is broken, e.g. `SRP`, `DRY`,
   `Open/Closed`, `Liskov`, `Dependency Inversion`, `Hexagonal: domain must not depend on adapters`,
   `Java Memory Model: happens-before`, `Check-then-act`, `Lock ordering`, `N+1 queries`,
   `Transactional outbox`, `Idempotency`, `Resource ownership (try-with-resources)`,
   `Acceptance criterion #2`. Leave the line out when nothing named applies.
4. **Fix**: one sentence, then a GitHub ```` ```suggestion ```` block **only** when the fix fits in the
   commented lines. Otherwise use a plain ```` ```java ```` snippet of at most ~10 lines.
5. **Footer**: `<sub>CR-<n> · claude-review</sub>` plus the hidden marker. IDs are sequential per PR
   and never reused. The marker is how later runs find and track the finding. Never leave it out.

## Inline vs overall

- **Inline**: the problem lives in one place (one file, one hunk). Anchor it on the exact line on the
  RIGHT side of the diff.
- **Overall** (review body): the problem spans 3+ places or several files, or it is about something
  missing (e.g. an unimplemented requirement). Add a `**Where:**` line listing `path:line` references.

## Verification replies (on an existing finding thread)

```markdown
✅ **Fixed** in abc1234: lookup and insert now go through `computeIfAbsent`.
<!-- claude-review:verdict id=CR-3 status=fixed sha=abc1234 -->
```

```markdown
❌ **Not fixed** in abc1234: `put` still runs outside the lock in `refresh()` (line 88).
**Still needed:** move the `put` inside the `synchronized` block or use `compute`.
<!-- claude-review:verdict id=CR-3 status=open sha=abc1234 -->
```

```markdown
⚠️ **Partially fixed** in abc1234: the main path is fixed, the retry path at line 120 is not.
<!-- claude-review:verdict id=CR-3 status=open sha=abc1234 -->
```

## Re-review report (a new PR comment after every push)

~~~markdown
## 🔁 Claude re-review · `896da4e` (since `4488288`)

**Verdict:** ❌ Changes requested · open: 🔴 7 · 🟠 4 · 🟡 1

### Previous findings
| ID | Sev | Title | Was | Now | What changed |
|---|---|---|---|---|---|
| CR-5 | 🔴 | `hitRatio()` integer division | ❌ Open | ✅ Fixed | guards zero, divides as `double` (L57) |
| CR-1 | 🔴 | Unsynchronised static map | ❌ Open | ⚠️ Partial | now `ConcurrentHashMap`; check-then-act remains (L32–34) |
| CR-2 | 🔴 | Static cache grows forever | ❌ Open | ❌ Open | still `static`, no size cap |

<details><summary>8 findings unchanged by this push</summary>

| ID | Sev | Title | Status |
|---|---|---|---|
| CR-3 | 🔴 | Cache never invalidated on publish | ❌ Open |
| … | | | |

</details>

### New findings
| ID | Sev | Category | Title | Where |
|---|---|---|---|---|
| CR-12 | 🔴 | Code Quality | Fix commit does not compile | [LiveVersionCache.java:40](<link to the inline comment>) |

### What's good
- **CR-5 fixed cleanly:** the zero guard plus `double` division is exactly right, and `hitRatio()` is now covered by `LiveVersionCacheTest.hitRatioMixed` (L57).
- **Good call on `ConcurrentHashMap`:** it removes the table-corruption risk for every reader, not just the cache path (L18).

<!-- claude-review:report sha=<HEAD_SHA> since=<SINCE_SHA> -->
~~~

Rules:
- One report per push, posted as a **new** comment so the PR shows the history of each fix round.
- "Was" is the status in the previous summary; "Now" is the verdict from this run.
- Notes are one line and cite the line number where the fix (or the remaining problem) is.
- With no new findings, the section says `None found in this push. ✅`.
- **What's good**: 1–3 bullets on things this push did well (a clean fix, a good test, a simpler design,
  a removed risk). Each bullet names the specific change and cites a line or test. No generic praise
  ("nice work", "looks good"). Never praise code that still has an open finding on the same lines. If
  nothing in the push stands out, leave the section out instead of inventing something.
- When nothing blocking is left, the verdict line reads `**Verdict:** ✅ Approved, all blocking findings resolved`.

## Summary comment (one per PR, edited in place on every run)

```markdown
## 🤖 Claude review: Changes requested

**Commit:** abc1234 · **Run:** 2 (verify)

| ID | Sev | Category | Title | Status |
|---|---|---|---|---|
| CR-1 | 🔴 | Concurrency | Check-then-act race on `versionCache` | ✅ Fixed |
| CR-2 | 🟠 | Performance | N+1 query loading set items | ❌ Open |
| CR-3 | 🟡 | Code Quality | Magic number for retry count | 💬 Accepted as-is |

### Requirements coverage
| # | Requirement | Status | Evidence |
|---|---|---|---|
| 1 | Publishing a set creates a new immutable version | ✅ Implemented | `PublishProductSetService.java:42` |
| 2 | Old versions stay readable | ❌ Missing | no read path for version ≠ latest |

**Blocking:** 1 open (🟠 1)

<!-- claude-review:summary sha=<full 40-char head sha> -->
```

Status values: `❌ Open`, `⚠️ Partial`, `✅ Fixed`, `💬 Accepted as-is` (reviewee's justification accepted),
`➖ Obsolete` (code removed).
