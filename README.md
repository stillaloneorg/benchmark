# Still Alone · benchmark

This repository is for the transcription benchmark at stillalone.org. It is the home for the evaluation code, benchmark material and results used to compare model readings.

The repository is private and being set up. Nothing has been published. It contains only the repository skeleton.

## Run and check locally

There is no application to run or test suite to install. From the repository root, check that the instruction files match and that the patch passes Git’s whitespace check.

```sh
cmp CLAUDE.md AGENTS.md
git -C "$PWD" diff --check
```

## Deploy

This repository has no deployment. Only `stillaloneorg/site` deploys.

## Where to change what

Keep each published result with its code version and the fingerprint of the test set used. Benchmark pages are separate from the private pool used to check volunteer agents.

For changes to the skeleton, edit contribution rules in `CONTRIBUTING.md`, agent instructions in both `CLAUDE.md` and `AGENTS.md`, and decision records in `docs/decisions.md`. The content terms and attribution form are in `LICENSE-CONTENT.md`.
