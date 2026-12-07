<!-- last-checked: 2026-10-18 -->
# research-line

<p align="center">
  <img src="logo.jpg" alt="research-line logo" width="925">
</p>

<p align="center">
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/GitHub_Org-research--line-0A2540?style=for-the-badge&logo=github" alt="GitHub Org Profile"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Public_Repos-10_indexed-blue?style=for-the-badge" alt="Public Repos"></a>
  <a href="https://github.com/open-bricks"><img src="https://img.shields.io/badge/Ecosystem-open--bricks-blue?style=for-the-badge" alt="Ecosystem open-bricks"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Domain-Open_Science_%26_Math_Physics-purple?style=for-the-badge" alt="Domain Open Science"></a>
  <a href="https://zenodo.org"><img src="https://img.shields.io/badge/Zenodo-DOIs_Archival-0298c3?style=for-the-badge&logo=zenodo" alt="Zenodo Archival DOIs"></a>
  <a href="https://github.com/research-line/.github/blob/main/llms.txt"><img src="https://img.shields.io/badge/LLM--Context-llms.txt-412991?style=for-the-badge" alt="LLM Context llms.txt"></a>
  <a href="https://github.com/research-line/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security_SLA-48h_Response-brightgreen?style=for-the-badge" alt="Security SLA 48h Response"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Verified-2026--10--18-blue?style=for-the-badge" alt="Verified 2026-10-18"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC--BY_4.0_%2F_MIT-green?style=for-the-badge" alt="License CC-BY 4.0 / MIT"></a>
</p>

<p align="center"><b>🇩🇪 <a href="README_de.md">Deutsche Version</a></b></p>

**Open-access research repositories with preprints, computational notebooks, proof notes, reproducible research data, and Zenodo DOI archival records.**

`research-line` collects public research work across mathematical physics (Functional Stability Theory), modified-gravity cosmology (Curvature Relaxation Model), conditional Riemann Hypothesis route analysis, number theory & Hecke quotient verification (HCT/abc conjecture), AI-society studies (Synthetic Worldview Reconstruction), computational biology theory (FST-Nash chaperone dynamics), and local-first bioinformatics research tools (`genotype-to-vcf`, `VFDistiller`, transferred from `biotec-line`). The repositories are intended for inspection, open science, peer review, citation, and follow-up research.

> [!NOTE]
> Machine-readable ecosystem context and repository mappings for AI agents and automated tools are available in **[llms.txt](https://github.com/research-line/.github/blob/main/llms.txt)**.
> Core public index verified against live GitHub API: **2026-10-18**; bioinformatics research tools transferred from `biotec-line` added **2026-12-07**.

> [!IMPORTANT]
> **Open Science & Status Boundaries:** Repositories in this organization contain research code, proof audits, preprints, and computational notebooks. Archival snapshot DOIs are hosted on Zenodo. Always check individual repository READMEs and `CITATION.cff` files for specific status boundaries (established, conditional, exploratory, or archived). None of the materials constitute medical, legal, financial, or investment advice.

---

## Open Science Architecture

```mermaid
flowchart TD
    subgraph Research_Pillars["research-line — Core Open Science Pillars"]
        FST["Functional Stability Theory<br/><b>functional-stability-theory</b>"]
        CRM["Cosmology & Modified Gravity<br/><b>crm-cosmology</b>"]
        RH["Riemann Hypothesis Route Analysis<br/><b>rh-even-dominance</b>"]
        HCT["abc Conjecture & Hecke Annihilators<br/><b>abc-hct</b>"]
        SWR["AI Elite Worldview Reconstruction<br/><b>ai-elite-swr</b>"]
        FST_NASH["Chaperone & Folding Game Theory<br/><b>fst-nash</b>"]
        BIO["Bioinformatics & Variant Workflows<br/><b>genotype-to-vcf</b> · <b>VFDistiller</b>"]
        RFEP["RFEP Bridge Framework<br/><b>rfep-framework</b> <i>(Archived)</i>"]
    end

    subgraph Outputs["Reproducibility & Archival Surfaces"]
        Zenodo["Zenodo Persistent DOIs<br/><i>(Archival Publication Snapshots)</i>"]
        Notebooks["Computational Notebooks & Proof Notes<br/><i>(Live GitHub Surface)</i>"]
        Data["Open Datasets, Prompts & Validation Outputs"]
    end

    subgraph Sister_Ecosystems["Sister Ecosystems & Networks"]
        OpenBricks["open-bricks<br/><i>(Dach-Organization)</i>"]
        EllmosAI["ellmos-ai<br/><i>(LLM-OS & Agent Stack)</i>"]
        UmBruch["um-bruch<br/><i>(Applied Health & Policy Studies)</i>"]
    end

    FST --> Notebooks & Zenodo
    CRM --> Notebooks & Zenodo
    RH --> Notebooks & Zenodo
    HCT --> Notebooks & Zenodo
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
| **Cosmology & Modified Gravity** | **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Curvature Relaxation Model papers and scripts for observational checks across CMB, Pantheon+, MOND, and SPARC |
| **AI Leadership Worldview Analysis** | **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Synthetic Worldview Reconstruction of AI elite statements, prompts, validation outputs, figures, and research data |
| **Protein Folding & Game Theory** | **[fst-nash](https://github.com/research-line/fst-nash)** | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **DTC DNA to VCF Conversion *(Research Use Only)*** | **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Local-first DTC DNA raw-data to VCF 4.2 converter (GRCh37/GRCh38, dbSNP/FASTA lookup, PySide6 GUI & headless CLI) |
| **VCF/gVCF Variant Annotation *(Research Use Only)*** | **[VFDistiller](https://github.com/research-line/VFDistiller)** | Local-first VCF/gVCF variant annotation & filtering desktop app (gnomAD, ClinVar-oriented fields, FASTA validation, research exports) |
| **Historical RFEP Material** | **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archived Renormalized Free-Energy Principle context and Zenodo-linked baseline material |

---

## Public Repository Directory

This index covers the 8 core public `research-line` repositories verified on GitHub as of **2026-10-18**, together with the 2 bioinformatics research tools (`genotype-to-vcf`, `VFDistiller`) transferred from [`biotec-line`](https://github.com/biotec-line) on **2026-12-07**. Private or internal draft repositories are intentionally excluded from the public directory.

| Repository | Status | Domain | Public Role & Description |
|---|---|---|---|
| **[.github](https://github.com/research-line/.github)** | Active | Organization Profile | GitHub start page, default community-health files, and machine-readable `llms.txt` context |
| **[abc-hct](https://github.com/research-line/abc-hct)** | Active | Number Theory | HCT abc research papers, proof notes, Manin symbol pairings over Hecke algebras, and reproducible no-Magma Hecke quotient artifacts |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Active | AI Society Research | Worldview reconstruction of public AI-leader statements with papers, prompts, validation outputs, figures, and reproducible data |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Active | Cosmology | Curvature Relaxation Model papers and code for modified-gravity checks across CMB, Pantheon+, MOND, and SPARC contexts |
| **[fst-nash](https://github.com/research-line/fst-nash)** | Active | Computational Biology | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | Active | Mathematical Physics | Functional Stability Theory programme material, domain proofs, applications, and reproducibility surfaces |
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Active | Bioinformatics *(Research Use Only)* | Local-first DTC DNA raw-data to VCF 4.2 converter with PySide6 GUI, headless CLI, GRCh37/GRCh38 detection, and dbSNP/FASTA lookup *(transferred from `biotec-line`)* |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archived | Mathematical Physics | Earlier RFEP bridge material; retained for citation, baseline comparison, and historical context |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | Active | Number Theory | Conditional Riemann Hypothesis research atlas with scripts, certificates, Zenodo records, and proof-audit status boundaries |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | Active | Bioinformatics *(Research Use Only)* | Local-first VCF/gVCF genetic variant annotation & filtering desktop app with gnomAD/ClinVar-oriented fields, FASTA validation, and research exports *(transferred from `biotec-line`)* |

> [!IMPORTANT]
> **Research Use Only — Bioinformatics Tools (`genotype-to-vcf`, `VFDistiller`):** Both tools transferred from [biotec-line](https://github.com/biotec-line) are strictly intended for bioinformatics research, teaching, software development, and reproducible local workflows. They are **not medical devices**, **not in-vitro diagnostic (IVD) products**, **not clinically validated**, and **not intended for diagnosis, prognosis, therapy decisions, or clinical interpretation of genetic results**. Users remain responsible for lawful handling of genetic data, local storage security, and interpretation by qualified professionals where health-related questions are involved.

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

`research-line` operates within a broader open-source and open-science organization network anchored by **[open-bricks](https://github.com/open-bricks)**:

| Organization | Primary Domain | Focus & Specialization |
|---|---|---|
| **[open-bricks](https://github.com/open-bricks)** | Umbrella / Dach | Parent organization connecting all software products, tools, and research frameworks |
| **[ellmos-ai](https://github.com/ellmos-ai)** | LLM-OS / AI Infra | Agent operating systems (BACH, Rinnsal), memory pillar (.MEMORY, USMC, gardener), MCP servers |
| **[file-bricks](https://github.com/file-bricks)** | Desktop Utilities | Local-first PySide6 desktop file management, duplicate detection, and storage apps |
| **[doc-bricks](https://github.com/doc-bricks)** | Document Tools | Markdown tools, PDF processing, OCR engines, and document workflow software |
| **[dev-bricks](https://github.com/dev-bricks)** | Developer Tools | Developer utilities and IDEs (DevCenter, CodeBox, pythonbox, MethodenAnalyser, CareCenter) |
| **[research-line](https://github.com/research-line)** | Open Science | Open-access research in mathematical physics, cosmology, number theory, and AI society |
| **[biotec-line](https://github.com/biotec-line)** | Bioinformatics *(Redirect)* | Legacy bioinformatics organization; `genotype-to-vcf` and `VFDistiller` moved to `research-line` |
| **[entertain-and-more](https://github.com/entertain-and-more)** | Entertainment | Games with AI integration, interactive chess (ChatAndChess), and audio tools (KlangpultLight) |
| **[assistassets-ai](https://github.com/assistassets-ai)** | Financial AI | Local-first financial analysis, indicators, and assistant tools (FinancialProof) |
| **[um-bruch](https://github.com/um-bruch)** | Applied Health | Public health policy studies, prescribing risk analysis, and systems medicine |
| **[lukisch](https://github.com/lukisch)** | Personal / Core | Personal profile, core developer repositories, and cross-discipline integration |

---

## Current Public Activity Snapshot

Live activity verified via GitHub API on **2026-10-18**. Dates are the UTC day
of the API's `pushed_at` field, not a local-time conversion:

| Repository | Last Public Push | Focus & Navigation Purpose |
|---|---:|---|
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | **2026-11-23** | Local-first DTC DNA raw-data to VCF 4.2 converter *(transferred from `biotec-line`; Research Use Only)* |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | **2026-11-22** | Local-first VCF/gVCF variant annotation desktop app *(transferred from `biotec-line`; Research Use Only)* |
| **[.github](https://github.com/research-line/.github)** | **2026-10-18** | Organization profile, community health files, and machine-readable `llms.txt` |
| **[fst-nash](https://github.com/research-line/fst-nash)** | **2026-10-15** | Potential-game diagnostics for chaperone systems and protein-folding regimes |
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | **2026-10-08** | Main hub for FST, domain proofs, mathematical-physics applications, and reproducibility material |
| **[abc-hct](https://github.com/research-line/abc-hct)** | **2026-10-04** | HCT abc research papers, proof notes, and reproducible no-Magma Hecke quotient rank certificates |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | **2026-10-03** | Curvature Relaxation Model papers and code for modified-gravity checks across CMB, Pantheon+, MOND, and SPARC |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | **2026-09-19** | Conditional Riemann Hypothesis research atlas with scripts, certificates, Zenodo records, and proof-audit boundaries |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | **2026-08-05** | Synthetic Worldview Reconstruction of AI Elite worldviews: papers, prompts, validation outputs, figures, and data |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | **2026-03-19** | Earlier RFEP bridge material; retained for citation, baseline comparison, and historical context *(Archived)* |

---

## How To Read & Cite These Repositories

- **Current Status:** Prefer the repository `README.md` and `CITATION.cff` where present for official citation metadata and current status annotations.
- **Archival Records:** Treat Zenodo DOI records as archival publication snapshots, while GitHub hosts live code, ongoing updates, and proof-audit updates.
- **Search Terms:** Search by exact repository names such as `research-line/abc-hct`, `research-line/functional-stability-theory`, `research-line/crm-cosmology`, `research-line/rh-even-dominance`, `research-line/fst-nash`, `research-line/ai-elite-swr`, `research-line/genotype-to-vcf`, or `research-line/VFDistiller`.
- **Key Discovery Phrases:** `research-line open-access research software`, `research-line Zenodo DOI reproducible research`, `research-line abc-hct`, `research-line abc conjecture Hecke quotient certificates`, `research-line Manin symbol pairing engine`, `research-line Functional Stability Theory`, `research-line FST domain proofs`, `research-line Curvature Relaxation Model CMB Pantheon MOND SPARC`, `research-line conditional Riemann Hypothesis proof audit`, `research-line AI elite worldview reconstruction`, `research-line chaperone systems FST-Nash`.
- **Machine Context:** Use [`research-line/.github/llms.txt`](https://github.com/research-line/.github/blob/main/llms.txt) for machine-readable ecosystem indexing.

---

<!-- last-checked: 2026-10-18 -->
