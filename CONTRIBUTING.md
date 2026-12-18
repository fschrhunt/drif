# Contributing

Smallness is the point. Prefer the fewest moving parts that solve the problem.
Keep changes focused and write one test for each behavior worth protecting.

Use Go 1.26 or newer and Python 3.9 or newer (standard library only, for the
release tooling):

```sh
./x hooks                   # once per clone: the pre-commit hook
./x check                   # fmt, vet, build and race tests
./x test ./internal/patch   # focused package tests
./x build -o drif ./cmd/drif
./x review                  # build this checkout and review its own changes with it
./x demo                    # build the demo repository and review it
```

`./x` defaults to `check`, which checks formatting without rewriting sources. CI
and release checks use the same command, including `go test -race ./...`.
`./x --help` lists targets; `./x fmt --check`, `./x lint`, `./x test` and
`./x build` run individual checks. Test and build arguments are forwarded to Go.
For distribution changes, also run `./x release-check` to build and verify all
four archives, including the extracted native binary. CI runs it on both systems.

Tests are hermetic and offline. `internal/git/real_test.go` builds throwaway
repositories in `t.TempDir()` and parses the output of the real git binary —
that seam is where the bugs are, so keep it exercised. `scripts/demo.sh` builds a repository that reads like one branch of real work for looking at by
hand, and `scripts/demo.sh --edges` builds the awkward cases — binary, symlink, CRLF, unicode
paths, mode-only change — that the renderer has to survive. Use the first to judge the experience
and the second when changing the renderer:

```sh
./x demo
./x demo --edges
```

Release notes are written when releasing. Keep
`README.md` and `docs/plan.md` true to the code; a stale comment is worse than
no comment.

Report issues with `drif --version`, `drif config` and what you expected. Remove
sensitive values before sharing output.

By contributing, you agree that your contributions are licensed under this
project's MIT license.

## Releases

See [docs/releasing.md](docs/releasing.md) for the one-time environment and
token setup.

`.github/release/release.sh vX.Y.Z` drafts the release notes, opens them in your
editor, and asks Actions to release. The workflow adds the notes to `CHANGELOG.md`
in a release commit, tags it, opens a PR that brings the changelog to main, then
builds the archives, attests them, publishes with the same notes and puts the
formula in [fschrhunt/homebrew-tap](https://github.com/fschrhunt/homebrew-tap).

## Formula updates

After publication, the release workflow writes the release's formula with
`.github/release/formula.sh` and commits it to `Formula/drif.rb` in
fschrhunt/homebrew-tap, but only while the release is the latest stable one. The
tap installs, tests and audits every formula on each change. To change the
formula, change `formula.sh`; the next release brings it.

## Dependency updates

Dependabot opens one weekly pull request for dependency and GitHub Actions updates. Review changes and required checks before merging.
