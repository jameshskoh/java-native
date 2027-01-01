# Agent instructions

The goal of this repo is working native Java POCs, quickly. Understanding the mechanisms in depth comes later, so questions about them are parked in `questions/`. The file format is in `questions/README.md`.

## Suggest deferring detours

When a question is a potential technical deep dive, or a detour from the current implementation goal:

1. Give a short answer if you have one readily available.
2. Suggest once that the question be deferred to `questions/`.
3. Create the file only if the user agrees. Record the context and any partial answer, then return to the implementation.

If the user wants to go deep now, do so and don't suggest deferring it again.

## Promote blockers

If a question stops the POC from working, don't defer it. Investigate until the POC is unblocked, then stop and suggest parking whatever is still unexplained.

## Suggest graduating reusable answers

When a question is answered and the answer is useful beyond this repo, suggest that the user graduate it to their knowledgebase. Never do this automatically. If they agree, keep a short conclusion and a pointer in the question file.
