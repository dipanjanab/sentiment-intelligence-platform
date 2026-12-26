# Contributing and Working Agreements

1. Pick or create a GitHub Issue.
2. Confirm scope and acceptance criteria.
3. Create a focused branch, e.g. `docs/approach-comparison` or `feat/basic-sentiment-api`.
4. Make a small, reviewable change.
5. Run relevant tests and checks.
6. Update docs and PROJECT_TRACKER.md.
7. Open a PR with context, evidence, and limitations.

## Commit examples
- `docs: add sentiment approach comparison`
- `feat: add batch sentiment endpoint`
- `test: cover empty feedback validation`
- `experiment: benchmark transformer baseline`

## Quality expectations
- Use typed, validated interfaces.
- Keep inference separate from persistence and reporting.
- Keep preprocessing consistent between training and inference.
- Record model and prompt versions.
- Include edge-case tests.
- Avoid unsupported performance claims.
- Never commit credentials or private feedback.

## PR checklist
- [ ] Purpose and acceptance criteria are clear.
- [ ] Tests or validation were run.
- [ ] Documentation and tracker updated.
- [ ] No secrets or sensitive data included.
- [ ] Limitations and follow-up work documented.
