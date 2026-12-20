<!-- last-checked: 2026-12-20 -->
# research-line

<p align="center">
  <img src="logo.jpg" alt="research-line logo" width="925">
</p>

<p align="center">
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/GitHub_Org-research--line-0A2540?style=for-the-badge&logo=github" alt="GitHub Org Profile"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Public_Repos-12_indexed-blue?style=for-the-badge" alt="Public Repos 12 indexed"></a>
  <a href="https://github.com/open201miles"><img src="https://img.shields.io/badge/Ecosystem-open201miles-blue?style=for-the-badge" alt="Ecosystem open201miles"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Domain-Open_Science_%26_Math_Physics-purple?style=for-the-badge" alt="Domain Open Science"></a>
  <a href="https://zenodo.org"><img src="https://img.shields.io/badge/Zenodo-DOIs_Archival-0298c3?style=for-the-badge&logo=zenodo" alt="Zenodo Archival DOIs"></a>
  <a href="https://github.com/research-line/.github/blob/main/llms.txt"><img src="https://img.shields.io/badge/LLM--Context-llms.txt-412991?style=for-the-badge" alt="LLM Context llms.txt"></a>
  <a href="https://github.com/research-line/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security_SLA-48h_Response-brightgreen?style=for-the-badge" alt="Security SLA 48h Response"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Verified-2026--12--20-blue?style=for-the-badge" alt="Verified 2026-12-20"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC--BY_4.0_%2F_MIT-green?style=for-the-badge" alt="License CC-BY 4.0 / MIT"></a>
</p>

<p align="center"><b>🇩🇪 <a href="README_de.md">Deutsche Version</a></b></p>

**Open-access research repositories with preprints, computational notebooks, proof notes, reproducible datasets, transparency templates, and Zenodo DOI archival records.**

`research-line` collects public research work across mathematical physics (Functional Stability Theory), modified-gravity cosmology (Curvature Relaxation Model), conditional Riemann Hypothesis route analysis, number theory & Hecke quotient verification (HCT/abc conjecture), fine-grained complexity dependency mapping (`eth-dependency-atlas`), AI-assisted research methodology & blank transparency forms (`ai-assisted-research`), AI-society studies (Synthetic Worldview Reconstruction), computational biology theory (FST-Nash chaperone dynamics), and local-first bioinformatics research tools (`genotype-to-vcf`, `VFDistiller`, transferred from `biotec-line`). The repositories are intended for inspection, open science, peer review, citation, and follow-up research.

> [!NOTE]
> Machine-readable ecosystem context and repository mappings for AI agents and automated tools are available in **[llms.txt](https://github.com/research-line/.github/blob/main/llms.txt)**.
> Complete public index (12 repositories: 11 active, 1 archived) verified against live GitHub API: **2026-12-20**.

> [!IMPORTANT]
> **Open Science & Status Boundaries:** Repositories in this organization contain research code, proof audits, preprints, living datasets, methodology companions, and computational notebooks. Archival snapshot DOIs are hosted on Zenodo. Always check individual repository READMEs and `CITATION.cff` files for specific status boundaries (established, conditional, pilot, exploratory, or archived). None of the materials constitute medical, legal, financial, or investment advice.

---

## Open Science Architecture

```mermaid
flowchart TD
    subgraph Research_Pillars["research-line — Core Open Science Pillars"]
        FST["Functional Stability Theory<br/><b>functional-stability-theory</b>"]
        CRM["Cosmology & Modified Gravity<br/><b>crm-cosmology</b>"]
        RH["Riemann Hypothesis Route Analysis<br/><b>rh-even-dominance</b>"]
        HCT["abc Conjecture & Hecke Annihilators<br/><b>abc-hct</b>"]
        ETH["Complexity Dependency Atlas<br/><b>eth-dependency-atlas</b> <i>(Pilot / Cond. A0)</i>"]
        AAR["AI-Assisted Research Transparency<br/><b>ai-assisted-research</b> <i>(Stage 1)</i>"]
        SWR["AI Elite Worldview Reconstruction<br/><b>ai-elite-swr</b>"]
        FST_NASH["Chaperone & Folding Game Theory<br/><b>fst-nash</b>"]
        BIO["Bioinformatics & Variant Workflows<br/><b>genotype-to-vcf</b> · <b>VFDistiller</b>"]
        RFEP["RFEP Bridge Framework<br/><b>rfep-framework</b> <i>(Archived)</i>"]
    end

    subgraph Outputs["Reproducibility & Archival Surfaces"]
        Zenodo["Zenodo Persistent DOIs<br/><i>(Archival Publication Snapshots)</i>"]
        Notebooks["Computational Notebooks & Proof Notes<br/><i>(Live GitHub Surface)</i>"]
        Data["Open Datasets, Forms, Prompts & Checksums"]
    end

    subgraph Sister_Ecosystems["Sister Ecosystems & Networks"]
        Open201["open201miles<br/><i>(mile201 Assistant Ecosystem)</i>"]
        Upto200["13upto200<br/><i>(Standalone Local-First Tools)</i>"]
        UmBruch["um-bruch<br/><i>(Applied Health & Policy Studies)</i>"]
    end

    FST --> Notebooks & Zenodo
    CRM --> Notebooks & Zenodo
    RH --> Notebooks & Zenodo
    HCT --> Notebooks & Zenodo
    ETH --> Data & Zenodo
    AAR --> Data & Zenodo
    SWR --> Data & Zenodo
    FST_NASH --> Notebooks
    BIO --> Notebooks & Data
    RFEP --> Zenodo

    Outputs --> Sister_Ecosystems
```

---

## Quick Navigation / Start Here

| Objective | Recommended Repository | Key Content & Context |
|---|---|---|
| **Broad Mathematical Physics Programme** | **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | Main FST hub with domain proofs (NS, YM, TU, DE, Hodge, BSD, P-vs-NP), applications, and reproducibility surfaces |
| **Riemann Hypothesis Route Analysis** | **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | Conditional RH route atlas with verification scripts, certificates, Zenodo records, and proof-audit boundaries |
| **abc Conjecture & Hecke Quotient Verification** | **[abc-hct](https://github.com/research-line/abc-hct)** | HCT abc research papers, proof notes, Manin symbol pairing engine over Hecke algebras, and reproducible no-Magma rank certificates |
| **Fine-Grained Complexity Dependency Map** | **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | Living open dataset (`v0.3` pilot, Zenodo DOI [`10.5281/zenodo.24024060`](https://doi.org/10.5281/zenodo.24024060)) classifying ETH/SETH/Gap-ETH/#ETH/3SUM/APSP results under Condition A0 |
| **AI-Assisted Research Methods & Forms** | **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | Stage 1 companion to the four-part Zenodo series ([`10.5281/zenodo.25308262`](https://doi.org/10.5281/zenodo.25308262)): reading guide, blank disclosure forms, and SHA-256 checksums |
| **Cosmology & Modified Gravity** | **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Curvature Relaxation Model papers and scripts for observational checks across CMB, Pantheon+, MOND, and SPARC |
| **AI Leadership Worldview Analysis** | **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Synthetic Worldview Reconstruction of AI elite statements, prompts, validation outputs, figures, and research data |
| **Protein Folding & Game Theory** | **[fst-nash](https://github.com/research-line/fst-nash)** | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **DTC DNA to VCF Conversion *(Research Use Only)*** | **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Local-first DTC DNA raw-data to VCF 4.2 converter (GRCh37/GRCh38, dbSNP/FASTA lookup, PySide6 GUI & headless CLI) |
| **VCF/gVCF Variant Annotation *(Research Use Only)*** | **[VFDistiller](https://github.com/research-line/VFDistiller)** | Local-first VCF/gVCF variant annotation & filtering desktop app (gnomAD, ClinVar-oriented fields, FASTA validation, research exports) |
| **Historical RFEP Material** | **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archived Renormalized Free-Energy Principle context and Zenodo-linked baseline material |

---

## Public Repository Directory

This index covers all **12 public `research-line` repositories** (11 active, 1 archived) verified against the live GitHub API on **2026-12-20**. Private or internal draft repositories are intentionally excluded from the public directory.

| Repository | Status | Domain | Public Role & Description |
|---|---|---|---|
| **[.github](https://github.com/research-line/.github)** | Active | Organization Profile | GitHub start page, default community-health files, and machine-readable `llms.txt` context |
| **[abc-hct](https://github.com/research-line/abc-hct)** | Active | Number Theory | HCT abc research papers, proof notes, Manin symbol pairings over Hecke algebras, and reproducible no-Magma Hecke quotient artifacts |
| **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | Active | Research Methodology | Stage 1 public companion to the four-part Zenodo series on AI-assisted research, review, and transparency (reading guide, blank forms, SHA-256 checksums) |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Active | AI Society Research | Worldview reconstruction of public AI-leader statements with papers, prompts, validation outputs, figures, and reproducible data |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Active | Cosmology | Curvature Relaxation Model papers and code for modified-gravity checks across CMB, Pantheon+, MOND, and SPARC contexts |
| **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | Active *(Pilot)* | Computational Complexity | Living open dataset (`v0.3`) mapping ETH/SETH/Gap-ETH/#ETH (and 3SUM/APSP) lower bounds into collision lists and rescue maps under Condition A0 |
| **[fst-nash](https://github.com/research-line/fst-nash)** | Active | Computational Biology | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | Active | Mathematical Physics | Functional Stability Theory programme material, domain proofs, applications, and reproducibility surfaces |
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Active | Bioinformatics *(Research Use Only)* | Local-first DTC DNA raw-data to VCF 4.2 converter with PySide6 GUI, headless CLI, GRCh37/GRCh38 detection, and dbSNP/FASTA lookup *(transferred from `biotec-line`)* |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archived | Mathematical Physics | Earlier RFEP bridge material; retained for citation, baseline comparison, and historical context |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | Active | Number Theory | Conditional Riemann Hypothesis research atlas with scripts, certificates, Zenodo records, and proof-audit status boundaries |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | Active | Bioinformatics *(Research Use Only)* | Local-first VCF/gVCF genetic variant annotation & filtering desktop app with gnomAD/ClinVar-oriented fields, FASTA validation, and research exports *(transferred from `biotec-line`)* |

> [!IMPORTANT]
> **Status Boundaries — Pilot Dataset & Research Use Only Tools:**
> - **`eth-dependency-atlas` (Condition A0):** All classifications assume the October 2026 reported refutations hold; as documented in the repository README (`2026-11-06`), none had been independently confirmed at pilot release. Check the repository for live revisions and issue corrections.
> - **`genotype-to-vcf` & `VFDistiller` (Research Use Only):** Both tools transferred from [biotec-line](https://github.com/biotec-line) are strictly intended for bioinformatics research, teaching, software development, and reproducible local workflows. They are **not medical devices**, **not in-vitro diagnostic (IVD) products**, **not clinically validated**, and **not intended for diagnosis, prognosis, therapy decisions, or clinical interpretation of genetic results**. Users remain responsible for lawful handling of genetic data, local storage security, and interpretation by qualified professionals where health-related questions are involved.

---

## Related Um:bruch Applied Research

Several applied health policy, prescribing risk, and diagnostic projects live under [um-bruch](https://github.com/um-bruch) as part of the wider open-research network:

| Repository | Domain | Description |
|---|---|---|
| **[regressangst](https://github.com/um-bruch/regressangst)** | Health Policy | Public study package on prescribing risk, certification errors, and care provision patterns |
| **[verordnungsampel](https://github.com/um-bruch/verordnungsampel)** | Health Informatics | Research-use prescribing-rule inspection software for public German rule sets |
| **[multiaxial-diagnostic-system](https://github.com/um-bruch/multiaxial-diagnostic-system)** | Clinical Psychology | Multiaxial diagnostic framework for structured clinical assessment research |
| **[system-medicine](https://github.com/um-bruch/system-medicine)** | Systems Medicine | Knowledge-graph work for pathway-centric differential medical reasoning |
| **[locuterra](https://github.com/um-bruch/locuterra)** | Civic Tech / Commons | Public-interest location-based civic network demonstrator and local commons platform |

---

## Ecosystem & Sister Organizations

In December 2026, the open-source ecosystem consolidated into the **201miles** organization family ([`open201miles`](https://github.com/open201miles), [`13upto200`](https://github.com/13upto200)). Legacy organizations remain listed below as migration pointers:

| Organization | Primary Domain | Focus & Specialization |
|---|---|---|
| **[open201miles](https://github.com/open201miles)** | Assistant Ecosystem | Primary public home of the **mile201** personal LLM assistant ecosystem (bundles, adaptive installer, shared UI, memory, agent orchestration; consolidated 2026-12-06) |
| **[13upto200](https://github.com/13upto200)** | Standalone Tools | Standalone local-first document, file, prompt, and developer utilities consolidated from the `*-bricks` and `ellmos` lines |
| **[research-line](https://github.com/research-line)** | Open Science | Open-access research in mathematical physics, cosmology, number theory, complexity theory, AI methodology, AI society, and bioinformatics research tools |
| **[um-bruch](https://github.com/um-bruch)** | Applied Health | Public health policy studies, prescribing risk analysis, and systems medicine |
| **[entertain-and-more](https://github.com/entertain-and-more)** | Entertainment | Games with AI integration, interactive chess (ChatAndChess), and audio tools (KlangpultLight) |
| **[open-bricks](https://github.com/open-bricks)** | Legacy Umbrella *(Retired)* | Retired umbrella organization; desktop apps moved to `13upto200`, AI/assistant stack moved to `open201miles` |
| **[ellmos-ai](https://github.com/ellmos-ai)** | Legacy LLM-OS *(Transitioning)* | Historical LLM-OS / agent stack organization; active public repositories consolidated into `open201miles` |
| **[file-bricks](https://github.com/file-bricks)** | Legacy Desktop *(Redirect)* | Legacy PySide6 file-management organization; active tools moved to `13upto200` |
| **[doc-bricks](https://github.com/doc-bricks)** | Legacy Document *(Redirect)* | Legacy Markdown/PDF/OCR organization; active tools moved to `13upto200` |
| **[dev-bricks](https://github.com/dev-bricks)** | Legacy Dev Tools *(Redirect)* | Legacy developer-tools organization; active utilities moved to `13upto200` |
| **[biotec-line](https://github.com/biotec-line)** | Legacy Bioinformatics *(Redirect)* | Legacy bioinformatics organization; `genotype-to-vcf` and `VFDistiller` moved to `research-line` |
| **[assistassets-ai](https://github.com/assistassets-ai)** | Legacy Financial AI *(Redirect)* | Legacy assistant organization; public tool `FinancialProof` moved to `13upto200` |
| **[lukisch](https://github.com/lukisch)** | Personal / Core | Personal profile, core developer repositories, and cross-discipline integration |

---

## Current Public Activity Snapshot

Live activity verified via GitHub API on **2026-12-20**. Dates are the UTC day
of the API's `pushed_at` field, not a local-time conversion:

| Repository | Last Public Push | Focus & Navigation Purpose |
|---|---:|---|
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | **2026-12-19** | Main hub for FST, domain proofs, mathematical-physics applications, and reproducibility material |
| **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | **2026-12-16** | Stage 1 companion, reading guide, blank forms, and SHA-256 checksums for the Zenodo series on AI-assisted research |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | **2026-12-15** | Conditional Riemann Hypothesis research atlas with scripts, certificates, Zenodo records, and proof-audit boundaries |
| **[abc-hct](https://github.com/research-line/abc-hct)** | **2026-12-15** | HCT abc research papers, proof notes, and reproducible no-Magma Hecke quotient rank certificates |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | **2026-12-14** | Curvature Relaxation Model papers and code for modified-gravity checks across CMB, Pantheon+, MOND, and SPARC |
| **[.github](https://github.com/research-line/.github)** | **2026-12-07** | Organization profile, community health files, and machine-readable `llms.txt` |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | **2026-12-06** | Synthetic Worldview Reconstruction of AI Elite worldviews: papers, prompts, validation outputs, figures, and data |
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | **2026-11-23** | Local-first DTC DNA raw-data to VCF 4.2 converter *(transferred from `biotec-line`; Research Use Only)* |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | **2026-11-22** | Local-first VCF/gVCF variant annotation desktop app *(transferred from `biotec-line`; Research Use Only)* |
| **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | **2026-11-06** | Living pilot dataset (`v0.3`, Condition A0) of results conditional on ETH/SETH/Gap-ETH/#ETH, 3SUM, and APSP |
| **[fst-nash](https://github.com/research-line/fst-nash)** | **2026-11-01** | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | **2026-03-19** | Earlier RFEP bridge material; retained for citation, baseline comparison, and historical context *(Archived)* |

---

## How To Read & Cite These Repositories

- **Current Status:** Prefer the repository `README.md` and `CITATION.cff` where present for official citation metadata and current status annotations.
- **Archival Records:** Treat Zenodo DOI records as archival publication snapshots, while GitHub hosts live code, ongoing updates, datasets, and proof-audit updates.
- **Search Terms:** Search by exact repository names such as `research-line/functional-stability-theory`, `research-line/ai-assisted-research`, `research-line/rh-even-dominance`, `research-line/abc-hct`, `research-line/crm-cosmology`, `research-line/eth-dependency-atlas`, `research-line/fst-nash`, `research-line/ai-elite-swr`, `research-line/genotype-to-vcf`, or `research-line/VFDistiller`.
- **Key Discovery Phrases:** `research-line open-access research software`, `research-line Zenodo DOI reproducible research`, `research-line abc-hct`, `research-line abc conjecture Hecke quotient certificates`, `research-line Manin symbol pairing engine`, `research-line Functional Stability Theory`, `research-line FST domain proofs`, `research-line Curvature Relaxation Model CMB Pantheon MOND SPARC`, `research-line conditional Riemann Hypothesis proof audit`, `research-line ETH dependency atlas fine-grained complexity`, `research-line AI-assisted research transparency forms`, `research-line AI elite worldview reconstruction`, `research-line chaperone systems FST-Nash`.
- **Machine Context:** Use [`research-line/.github/llms.txt`](https://github.com/research-line/.github/blob/main/llms.txt) for machine-readable ecosystem indexing.

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>

<!-- last-checked: 2026-12-20 -->
