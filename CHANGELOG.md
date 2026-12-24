# Changelog

All notable changes to the `research-line/.github` repository will be documented in this file.

## [2026-12-20]

### Added & Updated
- **Org Profile Health & Startseiten-Audit (Routine: `GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH`):** Full live-API reconciliation of all public `research-line` repositories via dedicated branch + PR for `githubbot-multi-bot`.
- **Closed 2 public index gaps (`10 -> 12` public repositories; 11 active, 1 archived):**
  - Added **[`ai-assisted-research`](https://github.com/research-line/ai-assisted-research)** (pushed `2026-12-16`): Stage 1 public companion to the four-part Zenodo series (`10.5281/zenodo.25308262`) with reading guide, blank forms, and SHA-256 checksums.
  - Added **[`eth-dependency-atlas`](https://github.com/research-line/eth-dependency-atlas)** (pushed `2026-11-06`): Living pilot dataset (`v0.3`, `10.5281/zenodo.24024060`) mapping results conditional on ETH/SETH/Gap-ETH/#ETH (and 3SUM/APSP), explicitly preserving the Condition A0 / unconfirmed-refutations status boundary.
- **Refreshed live UTC `pushed_at` activity snapshot (`2026-12-20`)** across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt`:
  - `functional-stability-theory` (`2026-12-19`), `ai-assisted-research` (`2026-12-16`), `rh-even-dominance` (`2026-12-15`), `abc-hct` (`2026-12-15`), `crm-cosmology` (`2026-12-14`), `.github` (`2026-12-07`), `ai-elite-swr` (`2026-12-06`), `genotype-to-vcf` (`2026-11-23`), `VFDistiller` (`2026-11-22`), `eth-dependency-atlas` (`2026-11-06`), `fst-nash` (`2026-11-01`), `rfep-framework` (`2026-03-19`, archived).
- **Updated sister-organization navigation:** Added `open201miles` and `13upto200` following the December 2026 ecosystem consolidation while retaining legacy organization links (`open-bricks`, `ellmos-ai`, `file-bricks`, `doc-bricks`, `dev-bricks`, `biotec-line`, `assistassets-ai`) as clear migration pointers.
- **Badges, diagrams, discoverability & attribution:** Updated repo-count (`12_indexed` / `12_indexiert`), ecosystem (`open201miles`), and verification (`2026--12--20`) badges; extended the EN/DE Mermaid `flowchart TD` architecture diagrams with `ai-assisted-research`, `eth-dependency-atlas`, `open201miles`, and `13upto200`; expanded search terms / discovery phrases; preserved `logo.jpg`, Research Use Only notices (`genotype-to-vcf`, `VFDistiller`), and all 5 verified `um-bruch` cross-links; added concise Geiger attribution lines.
- **Contract tests (`tests/test_profile_parity.py`):** Expanded `PUBLIC_REPOS` (`10 -> 12`), added `open201miles`/`13upto200` to `SISTER_ORGS`, updated verification date assertions to `2026-12-20` / `20. Dezember 2026`, and added explicit checks for Condition A0 and Research Use Only boundary wording.
- **Zero-leak invariant:** Verified 12 public repositories only; all 5 private repositories remain excluded.

## [2026-10-18]

### Added & Updated
- **Org Profile Health & Startseiten-Audit (Routine: GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH):** Turnusgemäßes Re-Audit des Organisationsprofils gegen die Live-GitHub-API (Akteur: claude-desktop).
- **Register-Vollabgleich (lückenlos):** `gh api orgs/research-line/repos --paginate` liefert 8 öffentliche Repositories (7 aktiv + 1 archiviert). Der Index aller vier Startseitenflächen führt genau diese 8 — **keine Lücke, kein Drift**. Die 5 verlinkten `um-bruch`-Projekte (`regressangst`, `verordnungsampel`, `multiaxial-diagnostic-system`, `system-medicine`, `locuterra`) sind live ebenfalls vollständig vorhanden.
- **Aktueller Aktivitäts-Snapshot (Stand 2026-10-18):** Aktualisierung der `pushed_at`-Aktivitätsdaten über alle Profilflächen (`profile/README.md`, `profile/README_de.md`, `README.md`, `llms.txt`); die Reihenfolge der Snapshot-Tabellen wurde entsprechend neu sortiert:
  - `.github`: Profil-Audit und Startseiten-Refresh am `2026-10-18`
  - `fst-nash`: Letzter Push am `2026-10-15` (vorher `2026-08-20` — stärkste Veränderung dieses Laufs, Aufstieg auf Platz 2)
  - `functional-stability-theory`: `2026-10-08` (vorher `2026-09-27`)
  - `abc-hct`: `2026-10-04` (vorher `2026-09-26`)
  - `crm-cosmology`: `2026-10-03` (vorher `2026-09-25`)
  - `rh-even-dominance`: `2026-09-19` (unverändert)
  - `ai-elite-swr`: `2026-08-05` (unverändert)
  - `rfep-framework`: `2026-03-19` (archiviertes Grundlagenframework, unverändert)
- **Badges & zweisprachige Parität:**
  - Verifikationsbadges auf `Verified-2026--10--18-blue` bzw. `Geprüft-2026--10--18-blue` aktualisiert, Repo-Zähler bleibt bei 8.
  - Prüftermine in EN und DE paritätisch nachgezogen (`2026-10-18` / `18. Oktober 2026`), `last-checked`-Kommentare und `## Last-checked`-Kopf in `llms.txt` ebenfalls.
  - Bestehende Shields.io-Badges, GFM-LLM-Note-/Important-Callouts, Mermaid-Architekturdiagramm (`flowchart TD`) und Start-Here-Tabellen unverändert erhalten.
- **Vertragstests (`tests/test_profile_parity.py`):**
  - Zeitstempel-Assertion auf `2026-10-18` / `18. Oktober 2026` nachgezogen; 9/9 Tests bestanden.
- **Zero-Leak-Invariante:** Bestätigung von 8 öffentlichen Repositories; keine privaten oder internen Repositories in den öffentlichen Flächen.

## [2026-09-28]

### Added & Updated
- **Org Profile Health & Startseiten-Audit (Routine: GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH):** Turnusgemäßes Re-Audit und Aktualisierung des Organisationsprofils gegen die Live-GitHub-API.
- **Aktueller Aktivitäts-Snapshot (Stand 2026-09-28):** Aktualisierung der `pushed_at`-Aktivitätsdaten über alle Profilflächen (`profile/README.md`, `profile/README_de.md`, `README.md`, `llms.txt`):
  - `.github`: Stand, CI-Härtung und Profil-Audit am `2026-09-28`
  - `functional-stability-theory`: Letzter Push am `2026-09-27` (FST-Beweis- und Programmdokumentation)
  - `abc-hct`: Letzter Push am `2026-09-26` (Hecke-Quotienten-Zertifikate)
  - `crm-cosmology`: Letzter Push am `2026-09-25` (Modifizierte Gravitation & Kosmologie-Notebooks)
  - `rh-even-dominance`: `2026-09-19` (Beweisaudits & Reduktionsanalysen)
  - `fst-nash`: `2026-08-20` (Chaperon- & Proteinfaltungs-Spieltheorie)
  - `ai-elite-swr`: `2026-08-05` (Synthetic Worldview Reconstruction)
  - `rfep-framework`: `2026-03-19` (Archiviertes Grundlagenframework)
- **Badges & Härtung:**
  - Verifikationsbadges auf `Verified-2026--09--28-blue` bzw. `Geprüft-2026--09--28-blue` aktualisiert.
  - Shields.io Badges, Mermaid-Diagramme (`lint_mermaid.py` 0 Fehler in 9 Dateien) und zweisprachige HTML- und Markdown-Parität verifiziert.
- **Vertragstests (`tests/test_profile_parity.py`):**
  - Zeitstempel-Assertion auf `2026-09-28` / `28. September 2026` aktualisiert; 9/9 Tests bestanden (100% grün).
- **Zero-Leak-Invariante:** Bestätigung von 8 öffentlichen Repositories und lückenlosem Schutz der 3 internen Repositories.

## [2026-09-20]

### Added & Updated
- **Org Profile Health & Startseiten-Audit (Routine: GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH):** Turnusgemäßes Re-Audit und Aktualisierung des Organisationsprofils gegen die Live-GitHub-API.
- **Aktueller Aktivitäts-Snapshot (Stand 2026-09-20):** Aktualisierung der `pushed_at`-Aktivitätsdaten über alle Profilflächen (`profile/README.md`, `profile/README_de.md`, `README.md`, `llms.txt`):
  - `functional-stability-theory`: Letzter Push am `2026-09-20` (FST-Beweis- und Programmdokumentation)
  - `.github`: Stand, CI-Härtung und Profil-Audit am `2026-09-20`
  - `crm-cosmology`: Letzter Push am `2026-09-19` (Modifizierte Gravitation & Kosmologie-Notebooks)
  - `rh-even-dominance`: Letzter Push am `2026-09-19` (Beweisaudits & Reduktionsanalysen)
  - `abc-hct`: Letzter Push am `2026-09-19` (Hecke-Quotienten-Zertifikate)
  - `fst-nash`: 2026-08-20
  - `ai-elite-swr`: 2026-08-05
  - `rfep-framework`: 2026-03-19 (Archiviert)
- **Discoverability & SEO-Enrichment (20/20 Parität):**
  - `research-line/rh-even-dominance`: Ergänzt um `analytic-number-theory`, `local-first`, `zero-egress` (20/20 Topics).
  - `research-line/ai-elite-swr`: Ergänzt um `computational-social-science`, `qualitative-analysis`, `worldview-analysis`, `zero-egress`, `local-first`, `reproducible-research` (20/20 Topics).
  - `fst-nash` gemäß `config/orgs.json` (`exclude_writes`) strikt unberührt gelassen.
- **Badges & Härtung:**
  - Hinzufügen des `Security_SLA-48h_Response` Badges und des Verifikationsbadges (`Verified-2026--09--20-blue` bzw. `Geprüft-2026--09--20-blue`).
- **Vertragstests (`tests/test_profile_parity.py`):**
  - Zeitstempel-Assertion auf `2026-09-20` / `20. September 2026` aktualisiert; 9/9 Tests bestanden.
- **Zero-Leak-Invariante:** Bestätigung von 8 öffentlichen Repositories und lückenlosem Schutz der 3 internen Repositories.

## [1.0.8] - 2026-09-14

### Changed
- Refreshed start page verification timestamps across all index surfaces (`profile/README.md`, `profile/README_de.md`, `README.md`, `llms.txt`, and `tests/test_profile_parity.py`) to `2026-09-14` (`14. September 2026`).
- Re-verified the complete public repository directory via live GitHub API: 8 public repositories remain visible (`.github`, `abc-hct`, `ai-elite-swr`, `crm-cosmology`, `fst-nash`, `functional-stability-theory`, `rfep-framework`, and `rh-even-dominance`); no public repository was missing from the profile.
- Synchronized the live public activity snapshot with latest GitHub pushes (`functional-stability-theory` 2026-09-13, `crm-cosmology` 2026-09-13, `.github` 2026-09-10, `abc-hct` 2026-09-10, `rh-even-dominance` 2026-09-02, `fst-nash` 2026-08-20, `ai-elite-swr` 2026-08-05, `rfep-framework` 2026-03-19).

### Verified
- Strict public/private boundary maintained: private research draft repositories remain intentionally absent from public profile surfaces.
- Contract tests cover the refreshed timestamp, complete public inventory, generic private-leak patterns, ecosystem links, Mermaid blocks, UTF-8 German umlauts, and security contacts.

## [1.0.7] - 2026-09-10

### Changed
- Refreshed start page verification timestamps across all index surfaces (`profile/README.md`, `profile/README_de.md`, `README.md`, `llms.txt`, and `tests/test_profile_parity.py`) to `2026-09-10` (`10. September 2026`).
- Synchronized live public activity snapshot with latest GitHub pushes from live API (`functional-stability-theory` 2026-09-10, `abc-hct` 2026-09-10, `rh-even-dominance` 2026-09-02, `.github` 2026-09-10, `fst-nash` 2026-08-20, `crm-cosmology` 2026-08-09, `ai-elite-swr` 2026-08-05).
- Integrated `locuterra` (civic tech / location-based digital commons demonstrator) into related Um:bruch research directory in `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Enhanced external discoverability for `research-line/abc-hct` on GitHub by setting its official Zenodo DOI homepage (`https://doi.org/10.5281/zenodo.21916900`) and adding targeted repository topics (`open-science`, `reproducible-research`, `zenodo`).

### Verified
- Live GitHub API inventory confirmed: 11 repositories total across `research-line` — 8 public (7 active, `rfep-framework` archived) and 3 private repositories.
- Strict zero-leak invariant maintained: zero private repositories exposed in public documentation or indices.
- All automated contract tests (`tests/test_profile_parity.py`) pass 100% (9/9).
- Mermaid diagram syntax verified (0 errors across all markdown files via `lint_mermaid.py`).

## [1.0.6] - 2026-08-24

### Fixed
- Corrected two push dates that were off by one day. `rh-even-dominance` and
  `functional-stability-theory` were listed as `2026-08-23`; the API reports
  `2026-08-22T23:51:52Z` and `2026-08-22T22:19:58Z`. Both fall on the 23rd once
  converted to CEST, so the previous pass recorded local time while the index
  claims the figures are "verified via GitHub API" - which serves UTC. Anyone
  re-checking would have seen the 22nd and concluded the index was wrong.
- Every snapshot heading in `README.md`, `profile/README.md`,
  `profile/README_de.md` and `llms.txt` now states that the dates are the UTC day
  of `pushed_at`, so the next pass does not repeat the conversion.

### Changed
- Verification timestamp advanced to `2026-08-24` across all four index surfaces.

### Verified
- Live read-only API on 2026-08-24: 11 repositories total - 8 public (7 active,
  `rfep-framework` archived) and 3 private. The public count of 8 and the
  active/archived split in the index match that readback.
- No private repository name appears in any public surface. Checked explicitly
  for all three.
- All 8 public repositories are named in `README.md`, both profile READMEs and
  `llms.txt`; `abc-hct` included with a valid link.
- Remaining, deliberately untouched: the snapshot tables are not strictly sorted
  by date - `.github` (2026-08-23) sits between entries dated 2026-08-20 and
  2026-08-09. That predates this pass, and reordering someone else's document
  without a mandate risks more than it fixes.
- No commit, push or GitHub write took place. The task's Definition of Done
  requires the local diff to remain reviewable until separate approval.

## [1.0.5] - 2026-08-23

### Changed
- Synchronized live public activity snapshot with latest GitHub pushes (`rh-even-dominance` 2026-08-23, `functional-stability-theory` 2026-08-23, `abc-hct` 2026-08-21, `fst-nash` 2026-08-20, `.github` 2026-08-23).
- Refreshed verification timestamps to `2026-08-23` across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt`.
- Enhanced `SECURITY.md` with comprehensive bilingual security policy, open science invariants, and direct security contacts (`security@open-bricks.org`, `security@ellmos.ai`, `support@lukasgeiger.com`, `lukas@open-bricks.org`).
- Re-verified complete 8 public repository inventory, strict privacy boundaries, and 1:1 bilingual parity.

## [1.0.4] - 2026-08-21

### Added
- Integrated public repository `abc-hct` (High-Characteristic-Torsion abc research papers, Manin symbol pairings over Hecke algebras, and deterministic rank certificates) into `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt`.
- Added `abc-hct` node to the Mermaid Open-Science architecture flowchart under `Research_Pillars`.
- Added automated contract test suite `tests/test_profile_parity.py` to enforce bilingual parity, encoding validity, public repository inventory, strict privacy boundaries, and timestamp synchronization.

### Changed
- Refreshed verification timestamps across all profile files to `2026-08-21`.
- Synchronized live public activity snapshot with latest GitHub pushes (`abc-hct` 2026-08-21, `functional-stability-theory` 2026-08-21, `rh-even-dominance` 2026-08-21, `fst-nash` 2026-08-20, `.github` 2026-08-21).
- Updated public repository count badge and inventory from 7 to 8 public repositories.
- Updated discovery phrases and search terms in `profile/README.md`, `profile/README_de.md`, and `llms.txt`.

## [1.0.3] - 2026-08-14

### Changed
- Refreshed verification timestamps to `2026-08-14` across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt`.
- Synchronized the live activity snapshot table with recent GitHub pushes (`fst-nash` 2026-08-13, `functional-stability-theory` 2026-08-13, `crm-cosmology` 2026-08-09, `rh-even-dominance` 2026-08-05, `ai-elite-swr` 2026-08-05, `.github` 2026-08-14).
- Updated sister organization descriptions in `profile/README.md` and `profile/README_de.md` to reflect current flagship tools across `dev-bricks`, `entertain-and-more`, and `open-bricks`.
- Synchronized `llms.txt` AI discovery search phrases, related repositories, and interpretation guidance.
- Verified 1:1 bilingual parity, genuine UTF-8 German umlauts, and markdown link integrity.

### Added
- Added standard `CHANGELOG.md` to track organization profile releases and audit history.

## [1.0.2] - 2026-08-06

### Changed
- Refreshed verification timestamps across profile documents to `2026-08-06`.
- Re-verified the public repository directory (7 public repositories: `.github`, `ai-elite-swr`, `crm-cosmology`, `fst-nash`, `functional-stability-theory`, `rfep-framework`, `rh-even-dominance`).
- Verified strict privacy boundary excluding all draft/internal repositories from public documentation.

## [1.0.1] - 2026-07-29

### Added
- Added German organization profile landing page `profile/README_de.md` with bilingual language switchers.
- Added interactive Mermaid architecture flowchart detailing Open Science Pillars, reproducibility outputs, and sister networks.
- Added modern Shields.io badges for GitHub Org, open-bricks ecosystem, Open Science domain, Zenodo DOIs, llms.txt, and CC-BY 4.0 / MIT license.
- Added machine-readable `llms.txt` for AI agent context and crawler discovery.
