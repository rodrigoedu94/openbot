# REVIEW.md — openbot

## Review evidence

Compare the base commit with the commit under review. Check the callers, tests and configuration. Follow the local rules for approval and merge.

- Give the commit SHA in the summary. For each finding, give the file and changed line, the condition, the expected result and the effect. Show how the change causes the problem or makes it worse.
- Give a test or a code path that shows the problem. Say which tests you ran. Use test data. Do not include secrets or personal data.
- Use **CRITICAL** for a proven risk of unauthorized access, data loss or a severe outage. Use **WARNING** for other regressions. Use **SUGGESTION** for optional changes with a clear benefit.
- Group findings by cause. Check earlier comments and the current commit. Do not repeat findings from other reviewers or report a fixed problem without new evidence.
- Omit unsupported claims, style preferences and unrelated old problems. If you need more information, say so once in the summary. Keep the summary short if there are no new findings.
