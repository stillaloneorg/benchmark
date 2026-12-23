# Working on the Still Alone benchmark

## Golden rules

- Every commit carries a `Signed-off-by:` line from the responsible person. The operator signs for work written by an agent.
- Keep secrets out of the repository, commit messages and logs.
- @fredestante approves every proposal and personally merges changes to `main`.
- Every change to `main` goes through a pull request. Never force-push to `main`.
- GitHub's ruleset "Protect main" enforces the pull request and refuses force pushes. An outside contributor's workflow runs only after @fredestante approves it.

## Where things live

Keep each published result with its code version and the fingerprint of the test set used. Benchmark pages are separate from the private pool used to check volunteer agents.

Record accepted decisions in `docs/decisions.md`. Use `LICENSE-CONTENT.md` for attribution.

## Invariants

- Hidden test pages and contest hold-out data are in no repository. Name a test set only by its fingerprint.
- No secret in the repository.
- Staging and production never share a database, a bucket or a repository.

## Voice of the copy

Use dry, exact British English. Give the metric, its units and the conditions of the run.

## Run and verify

From the repository root, compare the instruction files and check the patch for whitespace errors.

```sh
cmp CLAUDE.md AGENTS.md
git -C "$PWD" diff --check
```

## Workflow of a change

Propose the change and obtain approval from @fredestante before implementation. Submit the smallest change on a branch, signed off, with verification steps in the pull request. Update the affected guidance and record accepted decisions.

## State

Public. The scores are on the site, at /benchmark; nothing is published here yet. This skeleton has no application, test suite or deployment.
