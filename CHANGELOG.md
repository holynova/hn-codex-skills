# Changelog

## Unreleased

- Split `hn-project-publisher` into a thin end-to-end release orchestrator composing standalone `hn-cloudflare-deploy` (Cloudflare tools hub / standalone / gallery archive deployment and HTTPS/route verification) and `hn-portfolio-sync` (`xiaosang.cc` portfolio sync, live JSON readback, and GitHub Profile sync), while aligning with `beautify-github-readme`, `hn-web-analytics`, and `hn-website-completeness-check`.
- Add `hn-daily` orchestrator skill composing parallel software updates (`hn-ai-software-update`) and 7-day token telemetry (`hn-token-stats`) followed by serial skills sync (`hn-skills-sync`) and Mole disk cleanup/optimization (`hn-clean`).
- Add `hn-ai-software-update` to inventory and concurrently upgrade AI CLIs, Mole, `skills` CLI, and macOS AI apps across Homebrew, npm, pnpm (including legacy v5 shims), uv/pipx/cargo, and native self-updaters.
- Add `hn-skills-sync` to update third-party skills (`skills update -g -y`) and sync allowlisted `holynova/hn-codex-skills` skills across Codex, `.agents`, Claude, and Gemini/Antigravity directories while excluding `backup/`.
- Add `hn-token-stats` to report 7-day AI token consumption with 1/8-block precision progress bars and T3 Code Antigravity ACP coverage.
- Enhance `hn-clean` with `scripts/mole_cleanup.py` covering `mo clean`, `mo optimize`, non-interactive sudo safety, `df -k` before/after verification, and large-directory advisories.
- Add `hn-start` for project kickoff, requirements clarification, and assumption checks.
- Add `hn-vintage-book-cover` for illustrated Chinese literary jackets, with four visual references.

## 1.1.0 - 2026-11-19

- Add bilingual README preparation and validation to `hn-project-publisher`.

- Add `hn-ui-check`: batch UX audit of GitHub projects against ten product standards (novice main-flow walkthrough, localized copy, verified numbers, restrained confirmations, single accent color with warm grays, max four font sizes, typography and symbols, flat design system, responsive longest-copy layout, three-option mechanism). Portfolio-only scope, fixes on audit branches with unmerged PRs for batch merge by number, per-project records, summary report, and before/after comparison pages.
- Add `hn-clean` for macOS disk audits with Mole, authorized cleanup, and recoverable session and project removal.
- Add `hn-notebooklm-ppt`: end-to-end NotebookLM (`nlm`) CLI slide deck production and sharp Web/PDF delivery workflow covering multi-modal ingestion (long texts, Markdown, web/YouTube URLs, local video/audio transcripts), <=50-source notebook sharding, non-retrying CLI submission with `NOTEBOOKLM_RATE_LIMIT_MAX_RETRIES=0`, multi-profile isolation, `status=4` vs 429 backoff separation, non-destructive vector PDF overlays, lossless stream extraction with 2x Poppler overlay supersampling + `cwebp -q 90 -sharp_yuv`, and proportional fullscreen WebP viewing.
- Add `hn-hok-skin-prompt` with three mandatory in-game reference screenshots (狄仁杰·阴阳师, 曹操·经典, 阿轲·罗刹妄海), hero-anime matching matrix, master prompt formula, verified installation, and Xiaohongshu publishing format.
- Add hn-flowing-pen-art with five mandatory visual references, contour-hatching guidance, varied composition prompts, and verified image-preserving installation.

- Add `hn-ink-dance-sketch` with six required visual examples, sparse ink style guidance, and dance/costume diversity controls.
- Bundle the visual references in single-skill and full installer paths, with byte-for-byte installation verification.
- Add `twilight-anime-art`: atmospheric anime illustrations with shared twilight lighting and diverse subjects, architecture, objects and compositions. Bundle five mandatory full-size WebP visual examples, observation notes and reusable prompts; verify all five survive installation intact.

- Add `hn-color-woodcut`: multicolor woodcut generation with eight mandatory visual examples, an overview, palette recipes and provenance. Include it in the bundled installer and verify reference images survive installation.

## 1.0.0 - 2026-07-13

### Breaking Changes

- Remove the broad `hn-product-release-packager` skill in favor of focused, single-responsibility publishing skills.

### Fixes

- Block private keys, credential files, unsafe source maps, and secret-bearing content from Chrome extension upload packages.
- Reject manifest path traversal and malformed or forged PNG assets during Chrome extension release audits.
- Make the skill installer preflight and stage every target before atomic replacement, with rollback on failure.

### Maintenance

- Remove orphaned references and duplicate trigger guidance from focused skills.
- Replace fourteen large PNG examples with three visually verified, compressed WebP references.
- Add regression tests for Chrome release security and transactional installation.

## 0.2.0 - 2026-07-12

### Features

- Add `hn-project-publisher` for versioned GitHub, GitHub Pages, README, and portfolio publishing workflows.
- Add `hn-chrome-extension-publisher` for Chrome Web Store audits, materials, privacy pages, deterministic packaging, upgrades, and assisted dashboard submission.
