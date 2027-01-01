# Questions

Questions parked while building the POCs. Capturing one should take under a minute: only the frontmatter, title and context are required.

## Index

None yet. Add one line per question: `- [Question](file-name.md)`

To list the open ones, run this from the repo root:

```bash
grep -rl --exclude=README.md "^status: open" questions/
```

## Conventions

- One question per file, all directly in this folder.
- Name the file with a short slug and no number, e.g. `static-vs-dynamic-linking.md`.
- `status` is `open`, `partial` or `answered`. It lives only in the question file, not in the index.
- `raised-in` is the POC folder where the question came up.
- Mark each claim in an answer `[verified]` (say how it was checked) or `[unverified]`.

## Template

```markdown
---
status: open
raised-in: 1-hello-spring-boot
---
# The question, as a full sentence?

**Context:** What we were doing when this came up, and why it matters.

<!-- Everything below is optional. Delete what you don't use. -->

## Answer so far

- [verified] A claim, and how it was checked.
- [unverified] A claim nobody has checked yet.

## Next steps

## References
```
