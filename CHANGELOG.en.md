English | [中文版](CHANGELOG.md)

# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); newest first.
This file records **this fork's maintenance history** only (from 2026-08-27). The product
history of upstream
[`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) lives in
its own history and in the review ledger at [`docs/UPSTREAM.md`](docs/UPSTREAM.md). Per-commit
adopt/skip reasoning is recorded in [`docs/DECISIONS.md`](docs/DECISIONS.md).

---

## 2026-12-25

### Synced

- **Upstream synced to `52e78c7` (2.14.65; 213 commits).** Product skills updated throughout, `teardown.mjs` gains SSRF and size-limit guards, and the clay, exa and google-ads CLIs are fixed. Vendor integration cards are left out by policy.
- CodeQL action updated to 4.39.7.

## 2026-11-10

### Sync

- **Upstream sync to `7c18794` (59 commits; PR #953, issue #954).** 103 changed files: 98 came in (96 applied cleanly, conflicts in `.gitignore` and `tools/REGISTRY.md` resolved by hand) and 5 were kept as this fork's own or skipped by policy (both READMEs only take the skill catalog table). Content: every skill description shortened under new 500-character and 24,000-character caps (upstream 2.14.3 to 2.14.9), the trigger eval script and prompt sets, two `conversion-tracking` fixes, `jobs`, `reviews`, `adoption` and `compare` in `reverse-engineer-marketing`, the `social` ship-post reference, and a Post Bridge integration guide. The Livestorm listing (#942) was skipped under the partner policy. SkillSpector: `reviewed_partials` hashes renewed for `teardown.mjs` and `site-architecture/SKILL.md`, the `marketing-loops` entry dropped because that file no longer degrades, 45 findings read and recorded, 38 stale fingerprints removed. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

## 2026-11-05

### Changed

- Keep the `ruff>=0.16` compatibility floor and replace the expired `0.17.2` deferral with a standing `freshness-hold`; CI can still install the current release. Reassess when lint rules or options change. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

## 2026-10-24

### Changed (SkillSpector 2.12.0)

- **SkillSpector pin moves to 2.12.0 (`350e638`).** Fingerprints are carried over by hashing each finding with the old and new version (70), the 15 whose rule identity changed are recomputed under their earlier review, and 42 stale entries are removed; the gate follows the split reference reasons and the new binary-exclusion count; four reviewed partials cover apostrophes that the parser reads as open shell quotes. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

### Synced

- **Upstream synced through `e85f3cb` (693 commits; PR #895, issue #856).** Of 613 changed files, 580 now match upstream (including the new `conversion-tracking` and `link-building` skills), 1 follows upstream's deletion, the 21 this fork had changed are three-way merged (seven CLIs keep their secret-redacting output and gain upstream's exit-code fix), and 8 paid-partner files (AIsa, Omnia, Converly, Ploy) are skipped by policy. Partner mentions inside product skills stay as upstream wrote them, per the rule against rewriting product skills. Both READMEs pick up the skill table and install options. The three new upstream workflows get the repo guard. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

### Changed

- **The SkillSpector gate gains `reviewed_partials`.** When one file hits a parser limit or an undecidable quote reconstruction, a hand review can record an exception pinned to the file's SHA-256; any edit reopens it. All 73 new findings were read and are self-referential false positives.
- **SkillSpector pin `82bbe8b` → `fe7adc7`.** SkillSpector squashed its history again on 2026-09-27, leaving the old pin on no branch; the scanner source is identical.

## 2026-09-17

### Changed

- **SkillSpector pin moved to `82bbe8b` (53 upstream commits synced, still 2.11.2).** The old pin had been reachable only through Dependabot branches since the fork's history was squashed. The per-artifact budget now uses upstream's `SKILLSPECTOR_MAX_STATIC_ANALYSIS_SECONDS_PER_ARTIFACT`; the analyzer contract adds the three semantic analyzers the new build lists under `--no-llm` and accepts them only as disabled; the new finding identity rehashed 9 fingerprints, with no new findings. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

## 2026-09-15 (batch review)

### Skipped

- **Upstream PRs #586 (Glasser integration guide) and #587 (AIPM registry badge) are not adopted.** Both add a third-party vendor's own referral entry point upstream, the same category as the Converly and Ploy listings this fork already skips. #588 (completing the CLI catalog in `tools/clis/README.md`) waits until upstream merges it. The commit and issue axes had nothing new; the PR watermark moves to #588. Reasons in [`docs/DECISIONS.md`](docs/DECISIONS.md).

## 2026-09-11 (batch review)

### Synced

- **ai-seo 2.5.0 (upstream commit `5b2c000`, cherry-picked).** Format-volatility guidance and a
  new reference for the post-ChatGPT-5.6 drop in listicle/comparison citation share; pure product
  content and version bump, no fork-file conflicts.

### Skipped

- **Converly re-onboarding (`d4ff28a`) and the Ploy onboarding trio (`4fbe11f`/`88de9fd`/`5cd4a7e`).**
  Upstream restored the sponsor disclosure once payment cleared, but that's upstream's commercial
  relationship with the vendor, not this fork's; the existing sponsor-CTA skip policy stands. Seven
  upstream PRs are still open (#572, #573, #575, #580, #581, #582, #583) and deferred until merged.
  Reasoning in [`docs/DECISIONS.md`](docs/DECISIONS.md).

## 2026-09-11

### Changed

- **SkillSpector pin moved to 2.11.2 (`75bd6f3`).** Exact fingerprints are bound to the scanner version by design, so all of them were regenerated: 40 hashes replaced with every reason kept verbatim, and 5 entries that 2.11.2 no longer produces removed. Verified on an LF staging copy byte-identical to CI: all 50 skills pass, and the mutation probe is still caught. Details in [`docs/DECISIONS.md`](docs/DECISIONS.md).

### Fixed

- **The local gate was always red on a CRLF checkout.** A checkout made before `.gitattributes` keeps text files as CRLF, and exact fingerprints hash file content, so every baselined finding looked new locally. The self-scan now scans a staging copy made by `tools/stage_scan_input.py`: the files git sees (tracked plus not yet committed, without gitignored ones), with text files whose index copy is LF restored to LF, and binary, `eol=crlf` and untracked files copied byte for byte. On the local checkout with 466 CRLF files, all 50 skills pass.

## 2026-08-27 (review)

### Fixed

- **Windows CI checkout.** Upstream `CLAUDE.md` is a git symlink. With `core.symlinks=false` on Windows, `git add` stored the file body as the symlink target, and the runner failed with `Filename too long`. It is now a regular file, with a test that blocks git symlinks.
- **Relative links escaping the worktree.** `check_links.py` now rejects paths that resolve outside the repository root.
- **Issue/PR routing.** `ISSUE_TEMPLATE/config.yml` now links this fork's `CONTRIBUTING.md` and keeps a separate upstream product-contribution link. Skill-request and product-skill PR templates say not to open those against this fork.
- **Upstream validate-skill workflow.** `validate-skill.yml` now has the same official-repo gate as `sync-skills.yml` and `release.yml`.

### Added

- **`REVIEW.md`.** First project-review snapshot.

## 2026-08-27

### Added

- **Windows-first maintenance overlay.** `AGENTS.md`, `CLAUDE.md`, `FORK.md`, `NOTICE.md`,
  `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `docs/`, maintenance scripts under
  `tools/`, `tests/`, and GitHub workflows for CI, CodeQL, Dependabot, upstream review, and
  dependency freshness. CI runs Ubuntu 3.9–3.14 plus Windows Python 3.14: pytest, ruff (E9+F),
  `validate_skills.py`, `node --check`, and relative-link checks.
- **Public entry in Traditional Chinese and English only.** `README.md` is the Chinese
  primary file; `README.en.md` is the English mirror. Source and license credit stay;
  author promotion and sponsorship CTAs do not.

### Changed

- `sync-skills.yml` and `release.yml` now run only on the upstream official repository, so
  this fork cannot overwrite the Traditional Chinese README or auto-publish product releases.
