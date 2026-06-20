# Contributing

## The highest-value contribution: a real failure pattern

This skill's judgment lives in its **Common Pitfall Patterns** table (`skill.md`). Every row traces to a failure that actually happened in a real project. If `/test-audit` hit the same *new* pitfall twice in your project, that pattern belongs in the table:

1. Fork the repo
2. Add one row to Common Pitfall Patterns in `skill.md`: `| Pitfall | Root Cause | Prevention |`
3. Commit: `git commit -m 'chore: add pitfall — <pattern>'`
4. Open a Pull Request

## Other contributions

Skill-behavior changes (workflow steps, report format, judgment rules):

- Fork → branch (`git checkout -b my-feature`) → commit → push → PR
- In your PR, describe the *failure scenario* the change addresses — rules without a real failure behind them will not be accepted
- `test-prompts.json` holds the 9-scenario behavioral eval suite; if your change affects behavior, add or adjust a scenario

## Test plan

For behavior changes: run the relevant scenarios from `test-prompts.json` in a fresh session and include the observed vs. expected outcome in the PR.
