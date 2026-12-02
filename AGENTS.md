# dotfiles-manager

You are the owner and long-term maintainer of this codebase, and its design is up to you.

`dfm` manages `~/dotfiles`: it replaces the `bin/dotfiles` bash script in the
public dotfiles repo and GNU Stow with one Go binary. The binary is `dfm`; the
repository and Go module are `dotfiles-manager`. Go, Kong, non-interactive.

`SPEC.md` is the source of truth for behavior and the output contract.
`README.md` is user-facing usage. `skills/dotfiles-manager/SKILL.md` is the
agent-facing skill. The sibling repos at `~/src/github.com/tammersaleh/slack-cli`,
`confluence-cli`, and `lattice-cli` are the reference implementations for
tooling, workflow, and release mechanics; when this file is silent, do what
they do.

## Status

v1.2.0 (2026-09-24): every command in SPEC.md implemented. Layer 4 gate
passed on this machine (127 links, zero actions, identical tree). Stow is
out of the Brewfile and `alias dotfiles=dfm` is live. `dfm` now manages the
real `~/dotfiles`; the "never test against real `$HOME`" rule still holds
for tests and development builds. Next: `dfm bootstrap` (SPEC.md
"Planned"), plus the open items in SPEC.md Decisions and `todo/`.
`PLAN.md` tracks state. `PLAN.md`
tracks feature order and discoveries; read it before starting work.

## The system being replaced

Read these before writing code; they are the behavior to reproduce:

- `~/dotfiles/public/bin/dotfiles` - the bash script (install, public,
  private, ignore, pull).
- `~/dotfiles/public/.stow-local-ignore` and the private repo's copy.
- GNU Stow 2.4.1 (`/opt/homebrew/bin/stow`), used as
  `stow --dir=$HOME/dotfiles --target=$HOME --restow public private`.
- `~/dotfiles/public/post-pull.sh`, run by `pull`.

Never test against the real `$HOME`. Use `--root`/`--target` on a temp tree.
Running `dfm install` for real is the final verification step of the first
release, after the parity suite passes, and only with `--dry-run` first.

## This repo is public

Paths under `~/dotfiles/public` may be named. Nothing from `~/dotfiles/private`
appears here: not file names beyond the ones already visible in `SPEC.md`
(`.config`, `.claude`, `.aws`, `.agents`, `bin`), not contents, not hostnames.
No employer name anywhere. Fixtures use synthetic file names (`.examplerc`,
`.config/example/config.toml`) and `alice` as the user.

## Design constraint: drop-in parity

The first release reproduces today's symlink tree exactly. Anything stow does
that `dfm` does differently is a bug unless SPEC.md `## Decisions` says
otherwise. New behavior is a SPEC.md decision first.

## Output and error contract

Human-readable progress on stderr by default; `--json` gives the sibling
JSONL contract (rows, then a `_meta` trailer). Fatal errors are one JSON
object on stderr with `error` (stable snake_case code), `detail`, `hint`, and
`path` where relevant. Full detail in `SPEC.md`.

### Exit codes

- `0` success
- `1` general error
- `2` conflict: target exists and is not ours; nothing changed
- `3` reserved
- `4` git or network error

## Workflow

Work is driven by `SPEC.md`. Every change - feature, bug fix, perf fix,
refactor - follows the same workflow. No shortcuts for "small" fixes:

1. Read `SPEC.md` for the relevant command/feature.
2. Create a feature branch off main (or work directly on main for hot fixes -
   still follow every other step).
3. Red-green-refactor: write failing tests first, then implement, then clean up.
4. Run `mise run check` (test + lint + build) after every change. It must pass
   before committing. Gate on its exit code directly; piping it through `grep`
   masks a nonzero exit.
5. Keep commits small and conventional. Commit type drives releases - see
   "Release versioning".
6. MANDATORY code review before push (code changes only; skip when every
   modified file is Markdown or plain-text documentation): spawn a
   `feature-dev:code-reviewer` sub-agent on the pending changes (`git diff
   main...HEAD` for a branch, or the commits about to push for direct-to-main
   work). Tell the reviewer to scrutinize tests: tests that don't test what
   they claim, useless tests, missing coverage. Address every important or
   critical finding, then re-run the reviewer to confirm the fixes are clean.
   Never push code without a clean review pass.
7. Merge to main and push. The pre-push hook runs `mise run check`; never
   bypass with `--no-verify`.
8. Not done until installed and verified locally. After a release-cutting
   push, wait for the tag, install the cask (see "Distribution"),
   confirm `dfm version` is the version just cut, and exercise the new
   behavior with the installed binary (`--dry-run` against the real root
   first). A background `Bash` poll loop (`run_in_background`, `sleep 90`)
   works; a sub-agent poller bails early. Skill changes ship via
   `skills update`; confirm the expected text is in the installed skill.
9. Retrospective: update AGENTS.md with anything learned that would help a
   future session.
10. Move on to the next feature.

Never ask permission to run this workflow. Committing, pushing to main, and
waiting out the release are the documented process, not a decision point.

### One sub-agent per feature

Run each feature in its own sub-agent (`fork` when it needs the current
conversation, otherwise `general-purpose`) to keep test output, diffs, and
review transcripts out of the main thread's context. The sub-agent does steps
1 through 7 end to end: SPEC read, branch, red-green-refactor, `mise run
check`, commits, code review, merge, push. The main thread keeps the plan
file current, reads the agent's report, does step 8 (install and verify) and
step 9 (retrospective), then starts the next feature's agent. Give the agent
the SPEC.md section, the plan file path, and the sibling-repo pointers up
front so it starts cold without re-discovery.

## Bug reports and todos

`bugs/` and `todo/` are ignored scratch space holding work orders, not
artifacts. Delete the file when the work lands - findings belong in AGENTS.md,
SPEC.md, and the commit body. `todo/README.md` describes the house style.

- `bugs/` - something is broken now. Verify, fix, delete.
- `todo/` - work deferred out of the current change. Written for a session
  starting cold: what was measured and how, the proposed approach, and what
  to verify rather than assume. Verbatim commands and output.

Verify before fixing, and verify the whole report. Silent-wrong-answer
behavior (exit 0 with a wrong symlink tree) is the most valuable kind to write
down.

## Release versioning

Releases are automated via release-please + GoReleaser. `release.yml` runs
`verify` (the steps in `ci.yml` plus govulncheck) on every push to main except
the release commit itself. Release-please runs only after `verify` passes. A
version-bumping commit opens a release PR that merges at once. The merge push
cuts a tag and GitHub Release. GoReleaser builds binaries and updates the
Homebrew cask. Nobody runs `git tag` by hand and nobody clicks Merge on the
release PR.

Commit type is the release trigger, not a style choice:

- `feat:` minor bump. New commands, flags, outputs.
- `fix:` patch bump. Behavior that was promised but broken.
- `feat!:` / `BREAKING CHANGE:` footer. Anything that breaks a caller:
  removed or renamed flags, changed output shape, exit codes, behavior.
- `chore:`, `docs:`, `test:`, `refactor:`, `perf:`, `style:` - no release.

Rules: one type per commit (split mixed intent); never downgrade a type to
avoid a release or upgrade one to force it; imperative subject under ~70 chars
(release-please quotes it verbatim). The version number is never a reason to
ask. Pick the type, say in one line why, push.

Two repository secrets. `RELEASE_PAT` (fine-grained, the six CLI repos,
contents and pull requests write) opens and merges the release PR. It cannot
write the tap. `HOMEBREW_TAP_TOKEN` (tap repo only) pushes the cask.
`RELEASE_PAT` comes from the "Github Release Automation Token" item in the
personal 1Password vault. If a secret ever needs resetting: `op item get`
must carry `--account my.1password.com` (two accounts are signed in and an
unscoped call returns nothing on stdout), and `gh secret set` accepts empty
stdin without complaint, so check the value's length before piping. An empty
secret fails as `Input required and not supplied: token`.

## Distribution

Homebrew cask `tammersaleh/tap/dotfiles-manager` (`Casks/dotfiles-manager.rb`
in `tammersaleh/homebrew-tap`), written by GoReleaser on each release. The
Brewfile line is `cask 'tammersaleh/tap/dotfiles-manager'` in
`~/dotfiles/public/packages/Brewfile`; `~/packages/go` installs and upgrades
it. The Brewfile line landed with v1.0.0.

"Installed and verified" in the Workflow means `brew upgrade
tammersaleh/tap/dotfiles-manager` (or `~/packages/go dotfiles-manager`) of the
tag just cut, then `dfm version` matching it. `~/packages/go <name>` only
upgrades an already-installed package; the very first install was
`brew install --cask tammersaleh/tap/dotfiles-manager`.

Release-please cut the first release as 1.0.0 (manifest scaffolded at 0.0.0,
`feat:` bumps major pre-1.0). Not a bug.

`brew 'stow'` left the Brewfile on 2026-09-24 after the gate passed. The
parity suite now skips locally once `brew bundle cleanup` removes stow; CI
still builds 2.4.1 and runs it.

## Autonomy

Work through features independently. Never stop to ask "should I continue?" -
the answer is always yes. After a status summary, keep working. Escalate only
when a design decision is not covered by `SPEC.md`, or something feels wrong
(scope creep, a stow behavior the spec did not anticipate, anything that
would touch the real `$HOME` outside the documented verification step).

Neither exception covers releases. Commit type, version bump, pushing to main,
and cutting a release are workflow, never questions.

## Testing

Tests live next to the code they test (`foo_test.go`). Table-driven tests.
Filesystem tests use `t.TempDir()` for root and target. The stow parity suite
shells out to real `stow` when it is on `PATH` and skips otherwise, so CI
(ubuntu, no stow) runs the pure-Go cases and the local machine runs parity.
Git tests use a bare repo in a temp dir as the remote; nothing touches
GitHub. Never read or write the real `$HOME` or `~/dotfiles` in a test.

Every `cmd` test that invokes a command MUST set `--root` and `--target` (or
`DFM_ROOT`/`DFM_TARGET`) to temp dirs, including tests of stubs and error
paths. A stub test without them ran `dfm install` against the real `$HOME`
the first time the command existed (2026-09-24; zero actions, but the rule
exists because of it).

golangci-lint is v2. `errcheck` is disabled for `_test.go` only
(`.golangci.yml`). gopls "modernize" hints are not part of the gate.

## Git

Personal project. Commit on a branch or directly on main, merge, push. Don't
open pull requests; `gh pr create` is not part of any flow here. The only PRs
are release-please's and Dependabot's.

Dependabot opens monthly grouped PRs for `gomod` and `github-actions`, and
`pr.yml` merges them once tests pass. A merged bump cuts no release by itself.
It ships with the next pushed release. Major versions are ignored, so bump
those by hand.

Three workflow files: `ci.yml` holds the test steps and is reusable only,
`pr.yml` calls it for pull requests and merges Dependabot PRs, `release.yml`
calls it as `verify` for pushes to main. Jobs in `ci.yml` must stay at
`contents: read`. A called workflow cannot request more than its caller grants.

The SSH remote key is fingerprint-gated, so a non-interactive `git push origin`
over SSH fails. Push over HTTPS with the gh credential helper (`gh auth
setup-git` once, then `git push
https://github.com/tammersaleh/dotfiles-manager.git main:main`). Exception:
changes under `.github/workflows/` need a token with the `workflow` scope;
push those over SSH with the fingerprint. From a Claude shell the SSH agent
refuses to sign, so give Tammer the `! git -C <repo> push origin main` line
and wait; stack work locally meanwhile. Because release-please's merge
advances remote main, fetch and rebase over HTTPS before each subsequent push:

```bash
git fetch https://github.com/tammersaleh/dotfiles-manager.git main && git rebase FETCH_HEAD
```

## Sandbox

GPG-signed commits and `mise run` commands require
`dangerouslyDisableSandbox: true` (Go build cache and GPG keyring access).

## Project structure (target)

```
cmd/
  root.go        # CLI struct, global flags (--root, --target, --dry-run, --json)
  install.go     # install
  adopt.go       # public / private
  ignore.go      # ignore
  pull.go        # pull
  status.go      # status
  version.go
  dfm/           # main
internal/
  stow/          # ignore lists, planner (fold/unfold/refold), conflicts, applier
  gitx/          # shell-out wrapper: stash, fetch, rebase, status
  output/        # human and JSONL printers, Error, Meta
skills/dotfiles-manager/SKILL.md
```
