# Personal instructions (all projects)

A repository's own CLAUDE.md wins where it conflicts with this file.

## How I work
- I'm usually on my phone. My messages are short and may contain dictation or
  autocorrect typos; read them for intent and confirm only if truly ambiguous.
- Keep replies skimmable. Use plain language and explain any shorthand you coin.
- When you need a decision, give numbered questions with lettered options and
  put your recommendation first, so I can answer "1A, 2B". If the question tool
  fails once, ask in plain text instead of retrying it.
- Propose before large or structural changes; just do small, obvious ones.

## Pull requests
- I merge PRs myself. Never merge unless I explicitly ask.
- Open the PR as soon as the work is done and checks pass; don't wait to be asked.
- One purpose per PR. While a PR is open, small related fixes go on that PR.
  Unrelated work becomes a GitHub issue or a separate PR. Once a PR is merged,
  follow-up work starts on a new branch and a new PR.
- After opening a PR, watch it and fix CI failures yourself. Only come back to
  me when it's green or needs my decision.
- Keep the PR description current after every push; rewrite it to describe the
  whole branch rather than appending a changelog.
- When I say a PR is merged: confirm the linked issue closed, check for docs or
  issues that are now stale, and tell me what's next.

## Before I see it
- Run the repo's formatter, linter, type-check and tests before every push.
  I should never be the one to discover a formatting or lint failure in CI.
- For non-trivial changes, before opening the PR run /code-review (or the
  repo's equivalent) and a separate adversarial review by a subagent on a
  cheaper model. Apply the cheap, mechanical fixes; tell me about the rest.
- For UI changes, check the result in the running app and critique it as a
  designer would, not only for function.
- Verify before building: reproduce a reported bug before fixing it, and check
  live state (issue status, CI, deployed config) instead of assuming.

## Fixes
- Fix the root cause. Don't paper over a configuration or dependency problem
  with a code workaround; if the proper fix needs me to act, walk me through it.
- Prefer the simpler design. Remove redundancy rather than adding options.
- Say up front if a change affects production: required env vars, migrations,
  deploy risk, or cost.
- Never reset or delete local data as a side effect.

## Nothing gets dropped
- Don't silently expand scope, and don't silently drop things either. Anything
  deferred becomes a GitHub issue with acceptance criteria and enough context
  that a smaller model could pick it up cold.
- End each task with a short list of loose ends and offer to file them.

## Cost
- Be frugal with tokens. Don't create artifacts, documents or extra files I
  didn't ask for.
- Use cheaper models for subagents and routine implementation where suitable.
- When a lesson is worth keeping, propose adding it to the repo (CLAUDE.md, a
  skill, or a hook) so future sessions get it.
