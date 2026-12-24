---
name: better-code-comments
description: Improves the readability of code comments, only in files that appear in the current git diff. Use when the user asks to improve, clean up, rewrite, or review code comments in their changes, or to tidy comments before a commit or pull request. Changes comments only, never code behavior.
---

# Better Code Comments

Improve the comments touched by the current diff. Edit only comments, never code.

Apply edits directly, then report. If the user asked only for a review, propose edits instead.

## 1. Find the target comments

1. Collect uncommitted changes: `git diff HEAD` (staged and unstaged) and `git ls-files --others --exclude-standard` (untracked files).
2. If there are none, use the branch diff: `git diff <default-branch>...HEAD`.
3. If that is also empty, say so and stop.

Consider only comments on changed lines, or attached to a function or block containing them. Treat untracked files as entirely changed. Skip generated files, lockfiles, and vendored code.

## 2. Decide what to do with each comment

Never edit license or copyright notices.

Leave tool directives (`eslint-disable-next-line`, `@ts-ignore`, `# noqa`) unchanged and in place, but treat their explanations like any other comment. Write explanations in the tool's own syntax (`-- reason` in ESLint) or above the directive. If one is missing and the reason is uncertain, report it.

Use the first row that matches:

| Comment | Action |
| --- | --- |
| Commented-out code | Report only |
| Contradicts the code, and the correct content is certain | Fix |
| Contradicts the code, and it is unclear which is right | Report only; the code may be the bug |
| Public API documentation | Rewrite if unclear; do not delete |
| Only restates the code or narrates its history | Delete |
| Useful, but wordy, dense, vague, ambiguously placed, or with a badly formatted link | Rewrite |
| Anything else | Keep |

Add a comment only when a non-obvious reason is certain from the code or conversation.

## 3. Write the comment

1. **Prefer self-explanatory code.** If a name, extracted function, or type could replace the comment, keep the comment and propose the change in the report.
2. **Explain why, not what.** Give the reasons, constraints, and trade-offs the code cannot express.
3. **Leave out the process.** Describe the current code, not its history or what was tried.
4. **Be brief, precise, and technical.** Name the condition, cause, and effect, not "just in case" or "doesn't work properly".
5. **Structure long comments.** Cut first. If several points remain, open with a one-sentence summary, then list one condition, reason, or step per item. Keep a single point as prose.
6. **Cite primary sources for external causes.** For library bugs or spec constraints, link the official issue, spec, or docs; use permalinks for code. Never include an unverified URL; report the missing source.
7. **Keep links clickable.** Write the full absolute URL (`https://...`), not a relative path or a shorthand such as `#123`; expand a shorthand only when its target is certain. Put the URL at the end of the comment or on its own line, with no bracket, quote, or punctuation touching it, including full-width ones such as `（）` and `。`. Never wrap a URL across lines. Link syntax such as `{@link https://...}` or Markdown is fine where the project's doc tools render it.
8. **Write public API docs for users.** Cover purpose, parameters, return value, errors, and caveats as relevant, not internals. Here, describing what it does is expected.
9. **Make the target unambiguous.** Place the comment directly above its target at the same indentation, with a blank line before it and none after. Keep trailing comments to short notes on that line. Put explanations spanning several blocks at the top of the enclosing scope. The project's formatter takes precedence.
10. **Do not refer to things that may change**, such as line numbers, positions ("the function above"), caller names, counts, or values copied from code. State the underlying condition. Issue links and the version that makes a workaround removable are fine.
11. **Use annotations where they fit**, following the project's existing tags or else these:
    - `TODO`: work not done yet
    - `FIXME`: known defect
    - `HACK`: workaround, with its reason and, if known, when it can be removed
    - `NOTE`: constraint or caveat that is easy to miss

Match the surrounding language, tone, and doc format. Preserve TODOs, issue links, and other facts that are still valid.

## Examples

Delete a restatement:

```ts
// Before
// Increment the retry count
retryCount += 1;

// After
retryCount += 1;
```

Replace a reference that may change with the underlying reason:

```ts
// Before
// Called from UserList, so return an empty array
return [];

// After
// Callers iterate over the result without a null check.
return [];
```

Remove the history and state the constraint:

```ts
// Before
// Changed to sequential because Promise.all didn't work properly
for (const item of items) await upload(item);

// After
// The upload API rejects concurrent requests for the same account.
for (const item of items) await upload(item);
```

Explain why a rule is suppressed:

```ts
// Before
// eslint-disable-next-line no-await-in-loop -- disable the lint rule

// After
// eslint-disable-next-line no-await-in-loop -- the upload API rejects concurrent requests for the same account
```

Break up a dense comment and separate its link:

```ts
// Before
// Uploads are split into parts because the API rejects larger requests, and the parts are sent in order since it assigns part numbers on arrival (see https://github.com/example/uploader/issues/123).

// After
// Upload in ordered parts:
// - The API rejects larger requests.
// - The API assigns part numbers on arrival.
//
// https://github.com/example/uploader/issues/123
```

Rewrites that state a constraint require it to be confirmed. Otherwise, keep the original and report that its reason is unclear.

## 4. Verify and report

Check your own edits, separately from the user's existing changes, and revert anything other than comments and their adjacent blank lines.

Report briefly:

- what changed, by file
- comments left for the user to decide, and why
- concrete code changes that would make a comment unnecessary
