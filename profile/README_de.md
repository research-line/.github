<!-- last-checked: 2026-12-20 -->
# research-line

<p align="center">
  <img src="logo.jpg" alt="research-line logo" width="925">
</p>

<p align="center">
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/GitHub_Org-research--line-0A2540?style=for-the-badge&logo=github" alt="GitHub Org Profile"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Public_Repos-12_indexiert-blue?style=for-the-badge" alt="Öffentliche Repos 12 indexiert"></a>
  <a href="https://github.com/open201miles"><img src="https://img.shields.io/badge/Ecosystem-open201miles-blue?style=for-the-badge" alt="Ökosystem open201miles"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Domain-Open_Science_%26_Math_Physics-purple?style=for-the-badge" alt="Domain Open Science"></a>
  <a href="https://zenodo.org"><img src="https://img.shields.io/badge/Zenodo-DOIs_Archival-0298c3?style=for-the-badge&logo=zenodo" alt="Zenodo Archival DOIs"></a>
  <a href="https://github.com/research-line/.github/blob/main/llms.txt"><img src="https://img.shields.io/badge/LLM--Kontext-llms.txt-412991?style=for-the-badge" alt="LLM Kontext llms.txt"></a>
  <a href="https://github.com/research-line/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security_SLA-48h_Response-brightgreen?style=for-the-badge" alt="Security SLA 48h Response"></a>
  <a href="https://github.com/research-line"><img src="https://img.shields.io/badge/Gepr%C3%BCft-2026--12--20-blue?style=for-the-badge" alt="Geprüft 2026-12-20"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/Lizenz-CC--BY_4.0_%2F_MIT-green?style=for-the-badge" alt="Lizenz CC-BY 4.0 / MIT"></a>
</p>

<p align="center"><b>🇬🇧 <a href="README.md">English Version</a></b></p>

**Open-Access-Forschungsrepositories mit Preprints, mathematischen Beweisnotizen, Jupyter Notebooks, reproduzierbaren Datensätzen, Transparenz-Vorlagen und Zenodo-DOI-Archivierung.**

`research-line` bündelt öffentliche wissenschaftliche Arbeiten aus der mathematischen Physik (Functional Stability Theory), der Kosmologie modifizierter Gravitation (Curvature Relaxation Model), der routenbezogenen Riemann-Hypothesen-Analyse, der Zahlentheorie & Hecke-Quotienten-Verifikation (HCT/abc-Vermutung), der feinkörnigen Komplexitätstheorie (`eth-dependency-atlas`), der Methodik & Nachweisdokumentation KI-gestützter Forschung (`ai-assisted-research`), der KI-Gesellschaftsforschung (Synthetic Worldview Reconstruction), der theoretischen Computerbiologie (FST-Nash Chaperon-Dynamiken) sowie lokale Bioinformatik-Forschungswerkzeuge (`genotype-to-vcf`, `VFDistiller`, übertragen aus `biotec-line`). Alle Repositories dienen der Inspektion, der Open-Science-Prüfung, dem Peer Review, der Zitation und der weiterführenden Forschung.

> [!NOTE]
> Maschinenlesbarer Ökosystem-Kontext für KI-Agenten, Crawler und automatisierte Tools ist unter **[llms.txt](https://github.com/research-line/.github/blob/main/llms.txt)** verfügbar.
> Vollständiger öffentlicher Index (12 Repositories: 11 aktiv, 1 archiviert) geprüft gegen live GitHub-API: **20. Dezember 2026** (2026-12-20).

> [!IMPORTANT]
> **Open Science & Statusgrenzen:** Die Repositories dieser Organisation enthalten Forschungscode, Beweisaudits, Preprints, lebende Datensätze, Methodenbegleitmaterial und Berechnungsnotebooks. Archivarische Snapshot-DOIs sind auf Zenodo hinterlegt. Bitte beachten Sie die repo-spezifischen `README.md`- und `CITATION.cff`-Dateien bezüglich des konkreten Status (etabliert, konditional, Pilot, explorativ oder archiviert). Keiner der Inhalte stellt medizinische, rechtliche oder finanzielle Beratung dar.

---

## Open-Science-Architektur

```mermaid
flowchart TD
    subgraph Research_Pillars["research-line — Wissenschaftliche Hauptsäulen"]
        FST["Functional Stability Theory<br/><b>functional-stability-theory</b>"]
        CRM["Kosmologie & Modifizierte Gravitation<br/><b>crm-cosmology</b>"]
        RH["Riemann-Hypothese Routen-Analyse<br/><b>rh-even-dominance</b>"]
        HCT["abc-Vermutung & Hecke-Annihilatoren<br/><b>abc-hct</b>"]
        ETH["Komplexitäts-Abhängigkeitsatlas<br/><b>eth-dependency-atlas</b> <i>(Pilot / Bed. A0)</i>"]
        AAR["KI-gestützte Forschung & Transparenz<br/><b>ai-assisted-research</b> <i>(Stufe 1)</i>"]
        SWR["KI-Elite Weltbild-Rekonstruktion<br/><b>ai-elite-swr</b>"]
        FST_NASH["Chaperon- & Faltungstheorie<br/><b>fst-nash</b>"]
        BIO["Bioinformatik & Varianten-Workflows<br/><b>genotype-to-vcf</b> · <b>VFDistiller</b>"]
        RFEP["RFEP Brückenframework<br/><b>rfep-framework</b> <i>(Archiviert)</i>"]
    end

    subgraph Outputs["Reproduzierbarkeit & Archivierung"]
        Zenodo["Zenodo Persistente DOIs<br/><i>(Archivierte Publikations-Snapshots)</i>"]
        Notebooks["Berechnungs-Notebooks & Beweisnotizen<br/><i>(Live GitHub Surface)</i>"]
        Data["Offene Datensätze, Vorlagen, Prompts & Prüfsummen"]
    end

    subgraph Sister_Ecosystems["Schwester-Ökosysteme & Netzwerke"]
        Open201["open201miles<br/><i>(mile201 Assistenz-Ökosystem)</i>"]
        Upto200["13upto200<br/><i>(Eigenständige Local-First-Tools)</i>"]
        UmBruch["um-bruch<br/><i>(Angewandte Gesundheitsstudien)</i>"]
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

## Schnelleinstieg / Start-Empfehlung

| Forschungsziel | Empfohlenes Repository | Kerninhalte & Kontext |
|---|---|---|
| **Mathematisch-Physikalisches Programm** | **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | Haupt-FST-Hub mit Domain-Beweisen (NS, YM, TU, DE, Hodge, BSD, P-vs-NP), Anwendungen & Reproduzierbarkeit |
| **Riemann-Hypothesen Routen-Atlas** | **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | Konditionaler RH-Atlas mit Verifikations-Skripten, Zertifikaten, Zenodo-Einträgen & Beweisgrenzen |
| **abc-Vermutung & Hecke-Quotienten-Verifikation** | **[abc-hct](https://github.com/research-line/abc-hct)** | HCT abc-Forschungspapiere, Beweisnotizen, Manin-Symbol-Pairings über Hecke-Algebren und reproduzierbare Rang-Zertifikate ohne Magma |
| **Komplexitätstheoretische Abhängigkeitskarte** | **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | Lebender offener Datensatz (`v0.3` Pilot, Zenodo DOI [`10.5281/zenodo.24024060`](https://doi.org/10.5281/zenodo.24024060)) zu ETH/SETH/Gap-ETH/#ETH/3SUM/APSP unter Bedingung A0 |
| **Methodik & Vorlagen KI-gestützter Forschung** | **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | Stufe-1-Begleitrepo zur vierteiligen Zenodo-Reihe ([`10.5281/zenodo.25308262`](https://doi.org/10.5281/zenodo.25308262)): Lesehilfe, Leerformulare & SHA-256-Prüfsummen |
| **Kosmologie & Modifizierte Gravitation** | **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Curvature Relaxation Model (CRM) Arbeiten & Skripte für Checks bezüglich CMB, Pantheon+, MOND & SPARC |
| **KI-Führungsriegen Weltbild-Analyse** | **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Synthetic Worldview Reconstruction öffentlicher KI-Aussagen mit Preprints, Prompts, Validierungs-Daten & Abbildungen |
| **Proteinfaltung & Spieltheorie** | **[fst-nash](https://github.com/research-line/fst-nash)** | Potentialspiel-Diagnostik für Chaperon-Systeme und Proteinfaltungs-Regime |
| **DTC-DNA zu VCF-Konvertierung *(Nur für Forschungszwecke)*** | **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Local-First DTC-DNA-Rohdaten zu VCF 4.2 Konverter (GRCh37/GRCh38, dbSNP/FASTA, PySide6 GUI & Headless CLI) |
| **VCF/gVCF Varianten-Annotation *(Nur für Forschungszwecke)*** | **[VFDistiller](https://github.com/research-line/VFDistiller)** | Local-First VCF/gVCF Varianten-Annotation & Filterung (gnomAD, ClinVar-orientierte Felder, FASTA-Validierung, Forschungsexporte) |
| **Historisches RFEP-Material** | **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archivierte Grundlagen des Renormalized Free-Energy Principles mit Zenodo-Verlinkung |

---

## Öffentliches Repository-Verzeichnis

Dieser Index umfasst alle **12 öffentlichen Repositories** von `research-line` (11 aktiv, 1 archiviert), verifiziert gegen die live GitHub-API am **20. Dezember 2026**. Private oder interne Entwicklungs-Repositories sind im öffentlichen Verzeichnis bewusst ausgeschlossen.

| Repository | Status | Fachbereich | Rolle & Beschreibung |
|---|---|---|---|
| **[.github](https://github.com/research-line/.github)** | Aktiv | Organisationsprofil | GitHub-Startseite, Standard-Community-Dateien und maschinenlesbarer `llms.txt`-Kontext |
| **[abc-hct](https://github.com/research-line/abc-hct)** | Aktiv | Zahlentheorie | HCT abc-Forschungsarbeiten, Beweisnotizen, Manin-Symbol-Pairings über Hecke-Algebren und reproduzierbare Hecke-Quotienten-Artefakte ohne Magma |
| **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | Aktiv | Forschungsmethodik | Stufe-1-Begleitrepo zur vierteiligen Zenodo-Reihe zu KI-gestützter Forschung, Review und Transparenz (Lesehilfe, Leerformulare, SHA-256-Prüfsummen) |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | Aktiv | KI-Gesellschaftsforschung | Rekonstruktion von Weltbildern führender KI-Akteure mit Arbeiten, Prompts, Validierungen & reproduzierbaren Daten |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | Aktiv | Kosmologie | Curvature Relaxation Model Arbeiten und Code für modifizierte Gravitationsprüfungen |
| **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | Aktiv *(Pilot)* | Komplexitätstheorie | Lebender offener Datensatz (`v0.3`) zur Einordnung von ETH/SETH/Gap-ETH/#ETH- (sowie 3SUM/APSP-)Schranken in Kollisions- und Rettungskarten unter Bedingung A0 |
| **[fst-nash](https://github.com/research-line/fst-nash)** | Aktiv | Computerbiologie-Theorie | Potentialspiel-Diagnostik für Chaperon-Systeme und Proteinfaltungs-Regime |
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | Aktiv | Mathematische Physik | Functional Stability Theory Programmmaterial, Domain-Beweise und Reproduzierbarkeitsflächen |
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | Aktiv | Bioinformatik *(Nur für Forschungszwecke)* | Local-First DTC-DNA-Rohdaten zu VCF 4.2 Konverter mit PySide6 GUI, Headless CLI, GRCh37/GRCh38 Erkennung und dbSNP/FASTA-Abgleich *(übertragen aus `biotec-line`)* |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | Archiviert | Mathematische Physik | Früheres RFEP-Brückenmaterial; aufbewahrt für Zitationen, Vergleiche und Historie |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | Aktiv | Zahlentheorie | Konditionaler Riemann-Hypothesen-Atlas mit Skripten, Zertifikaten, Zenodo-Einträgen & Beweisgrenzen |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | Aktiv | Bioinformatik *(Nur für Forschungszwecke)* | Local-First VCF/gVCF Varianten-Annotation & Filterung mit gnomAD/ClinVar-orientierten Feldern, FASTA-Validierung und Forschungsexporten *(übertragen aus `biotec-line`)* |

> [!IMPORTANT]
> **Statusgrenzen — Pilot-Datensatz & Forschungsvorbehalt (Research Use Only):**
> - **`eth-dependency-atlas` (Bedingung A0):** Alle Klassifikationen setzen voraus, dass die im Oktober 2026 berichteten Widerlegungen zutreffen; laut Repository-README (`2026-11-06`) lag zum Pilot-Release keine unabhängige Bestätigung vor. Bitte beachten Sie laufende Aktualisierungen und Korrektur-Issues im Repository.
> - **`genotype-to-vcf` & `VFDistiller` (Nur für Forschungszwecke):** Beide aus [biotec-line](https://github.com/biotec-line) übertragenen Werkzeuge dienen ausschließlich der bioinformatischen Forschung, Lehre, Softwareentwicklung und reproduzierbaren lokalen Workflows. Sie sind **keine Medizinprodukte**, **keine In-vitro-Diagnostika (IVD)**, **nicht klinisch validiert** und **nicht für die Diagnose, Prognose, Therapieentscheidung oder klinische Interpretation genetischer Befunde bestimmt**. Die Verantwortung für den rechtmäßigen Umgang mit genetischen Daten und die lokale Speichersicherheit liegt bei den Nutzerinnen und Nutzern.

---

## Verwandte angewandte Forschung (Um:bruch)

Einige angewandte Gesundheitspolitik-, Verordnungsrisiko- und Diagnostikprojekte werden unter [um-bruch](https://github.com/um-bruch) gepflegt:

| Repository | Fachbereich | Beschreibung |
|---|---|---|
| **[regressangst](https://github.com/um-bruch/regressangst)** | Gesundheitspolitik | Öffentliches Studienpaket zu Verordnungsrisiken, Prüfanträgen und Versorgungsmustern |
| **[verordnungsampel](https://github.com/um-bruch/verordnungsampel)** | Gesundheitsinformatik | Software zur automatischen Prüfung deutscher Verordnungs- und Arzneimittelregeln |
| **[multiaxial-diagnostic-system](https://github.com/um-bruch/multiaxial-diagnostic-system)** | Klinische Psychologie | Multiaxiales Diagnostiksystem für strukturierte klinische Diagnostikforschung |
| **[system-medicine](https://github.com/um-bruch/system-medicine)** | Systemmedizin | Wissensgraph-Entwicklung für pfadzentrierte differentialmedizinische Logik |
| **[locuterra](https://github.com/um-bruch/locuterra)** | Civic Tech / Gemeingüter | Standortbasierte bürgerschaftliche Plattform für digitale Gemeingüter |

---

## Ökosystem & Schwester-Organisationen

Im Dezember 2026 wurde das Open-Source-Ökosystem in der **201miles**-Organisationsfamilie konsolidiert ([`open201miles`](https://github.com/open201miles), [`13upto200`](https://github.com/13upto200)). Frühere Organisationen bleiben unten als Migrations-Wegweiser erhalten:

| Organisation | Hauptbereich | Spezialisierung & Fokus |
|---|---|---|
| **[open201miles](https://github.com/open201miles)** | Assistenz-Ökosystem | Öffentliche Heimat des persönlichen LLM-Assistenzsystems **mile201** (Bundles, adaptiver Installer, gemeinsame Oberfläche, Speicher, Agenten-Orchestrierung; konsolidiert 2026-12-06) |
| **[13upto200](https://github.com/13upto200)** | Eigenständige Tools | Eigenständige Local-First-Werkzeuge für Dokumente, Dateien, Prompts und Entwicklung (konsolidiert aus den `*-bricks`- und `ellmos`-Linien) |
| **[research-line](https://github.com/research-line)** | Open Science | Open-Access-Forschung in mathematischer Physik, Kosmologie, Zahlentheorie, Komplexitätstheorie, KI-Forschungsmethodik, KI-Gesellschaft & Bioinformatik |
| **[um-bruch](https://github.com/um-bruch)** | Angewandte Gesundheit | Studien zur Versorgungssicherheit, Verordnungsampel und Systemmedizin |
| **[entertain-and-more](https://github.com/entertain-and-more)** | Entertainment | Spiele mit KI-Integration, interaktives Schach (ChatAndChess) und Audio-Tools (KlangpultLight) |
| **[open-bricks](https://github.com/open-bricks)** | Dachstruktur *(abgelöst)* | Abgelöste Dachorganisation; Desktop-Apps liegen unter `13upto200`, der KI-/Assistenz-Stack unter `open201miles` |
| **[ellmos-ai](https://github.com/ellmos-ai)** | LLM-OS *(im Übergang)* | Frühere LLM-OS-/Agenten-Organisation; aktive öffentliche Repositories wurden nach `open201miles` konsolidiert |
| **[file-bricks](https://github.com/file-bricks)** | Desktop-Tools *(Wegweiser)* | Frühere PySide6-Dateiverwaltungs-Organisation; aktive Tools sind nach `13upto200` umgezogen |
| **[doc-bricks](https://github.com/doc-bricks)** | Dokumenten-Tools *(Wegweiser)* | Frühere Markdown-/PDF-/OCR-Organisation; aktive Tools sind nach `13upto200` umgezogen |
| **[dev-bricks](https://github.com/dev-bricks)** | Entwickler-Tools *(Wegweiser)* | Frühere Entwicklerwerkzeug-Organisation; aktive Werkzeuge sind nach `13upto200` umgezogen |
| **[biotec-line](https://github.com/biotec-line)** | Bioinformatik *(Wegweiser)* | Frühere Bioinformatik-Organisation; `genotype-to-vcf` und `VFDistiller` sind nach `research-line` umgezogen |
| **[assistassets-ai](https://github.com/assistassets-ai)** | Finanz-KI *(Wegweiser)* | Frühere Assistenz-Organisation; `FinancialProof` ist nach `13upto200` umgezogen |
| **[lukisch](https://github.com/lukisch)** | Persönlich / Core | Persönliches Profil, Core-Entwickler-Repositories und disziplinübergreifende Integration |

---

## Aktueller Aktivitäts-Snapshot

Verifizierte Stand-Metadaten via GitHub-API am **20. Dezember 2026** (2026-12-20).
Die Datumsangaben sind der UTC-Tag von `pushed_at`, nicht in Ortszeit umgerechnet:

| Repository | Letzter Push | Ausrichtung & Navigation |
|---|---:|---|
| **[functional-stability-theory](https://github.com/research-line/functional-stability-theory)** | **2026-12-19** | Haupt-FST-Hub für Domain-Beweise, Anwendungen & Reproduzierbarkeitsflächen |
| **[ai-assisted-research](https://github.com/research-line/ai-assisted-research)** | **2026-12-16** | Stufe-1-Begleitrepo mit Lesehilfe, Leerformularen & SHA-256-Prüfsummen zur Zenodo-Reihe KI-gestützte Forschung |
| **[rh-even-dominance](https://github.com/research-line/rh-even-dominance)** | **2026-12-15** | Konditionaler Riemann-Hypothesen-Atlas mit Skripten, Zertifikaten & Zenodo-Einträgen |
| **[abc-hct](https://github.com/research-line/abc-hct)** | **2026-12-15** | HCT abc-Forschungsarbeiten, Beweisnotizen und reproduzierbare Hecke-Quotienten-Rangzertifikate |
| **[crm-cosmology](https://github.com/research-line/crm-cosmology)** | **2026-12-14** | Curvature Relaxation Model Arbeiten & Code für modifizierte Gravitationsprüfungen |
| **[.github](https://github.com/research-line/.github)** | **2026-12-07** | Organisationsprofil, Community-Dateien & maschinenlesbares `llms.txt` |
| **[ai-elite-swr](https://github.com/research-line/ai-elite-swr)** | **2026-12-06** | KI-Elite-Weltbildrekonstruktion: Preprints, Prompts, Validierungsdaten & Abbildungen |
| **[genotype-to-vcf](https://github.com/research-line/genotype-to-vcf)** | **2026-11-23** | Local-First DTC-DNA-Rohdaten zu VCF 4.2 Konverter *(übertragen aus `biotec-line`; nur für Forschungszwecke)* |
| **[VFDistiller](https://github.com/research-line/VFDistiller)** | **2026-11-22** | Local-First VCF/gVCF Varianten-Annotation Desktop-App *(übertragen aus `biotec-line`; nur für Forschungszwecke)* |
| **[eth-dependency-atlas](https://github.com/research-line/eth-dependency-atlas)** | **2026-11-06** | Lebender Pilot-Datensatz (`v0.3`, Bedingung A0) zu ETH/SETH/Gap-ETH/#ETH, 3SUM und APSP |
| **[fst-nash](https://github.com/research-line/fst-nash)** | **2026-11-01** | Potentialspiel-Diagnostik für Chaperon-Systeme und Proteinfaltungs-Regime |
| **[rfep-framework](https://github.com/research-line/rfep-framework)** | **2026-03-19** | Früheres RFEP-Brückenmaterial; aufbewahrt für Zitationen, Vergleiche und Historie *(Archiviert)* |

---

## Zitation & Leseweise dieser Repositories

- **Aktueller Status:** Nutzen Sie die `README.md`- und `CITATION.cff`-Dateien des jeweiligen Repositories für offizielle Zitationsmetadaten und aktuelle Statusbeschreibungen.
- **Archivarische Datensätze:** Betrachten Sie Zenodo-DOI-Einträge als persistente Publikations-Snapshots, während GitHub den lebenden Code, Datensätze, laufende Audits und Beweisaktualisierungen bereitstellt.
- **Suchbegriffe:** Nutzen Sie exakte Repository-Namen wie `research-line/functional-stability-theory`, `research-line/ai-assisted-research`, `research-line/rh-even-dominance`, `research-line/abc-hct`, `research-line/crm-cosmology`, `research-line/eth-dependency-atlas`, `research-line/fst-nash`, `research-line/ai-elite-swr`, `research-line/genotype-to-vcf` oder `research-line/VFDistiller`.
- **Wichtige Discovery-Phrasen:** `research-line open-access research software`, `research-line Zenodo DOI reproducible research`, `research-line abc-hct`, `research-line abc conjecture Hecke quotient certificates`, `research-line Manin symbol pairing engine`, `research-line Functional Stability Theory`, `research-line FST domain proofs`, `research-line Curvature Relaxation Model CMB Pantheon MOND SPARC`, `research-line conditional Riemann Hypothesis proof audit`, `research-line ETH dependency atlas fine-grained complexity`, `research-line AI-assisted research transparency forms`, `research-line AI elite worldview reconstruction`, `research-line chaperone systems FST-Nash`.
- **Maschinenlesbarer Kontext:** Nutzen Sie [`research-line/.github/llms.txt`](https://github.com/research-line/.github/blob/main/llms.txt) für KI-Crawler und automatisierte Agenten.

---

<sub>Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt</sub>

<!-- last-checked: 2026-12-20 -->
