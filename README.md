# TEMDB — Turkish Ethnomedicinal Database

Official GitHub Pages interface for the **Turkish Ethnomedicinal Database (TEMDB)**.

TEMDB is a curated and standardized resource of medicinal plant and ethnoveterinary use-reports documented in peer-reviewed ethnobotanical studies conducted in Türkiye.

## Current release

**TEMDB v1.2 — 2018–2020**

- 4,408 use-reports (4,248 medicinal, 160 ethnoveterinary)
- 794 species and 32 genus-level identifications (922 accepted taxa including infraspecific ranks)
- 361 genera
- 98 families
- 37 peer-reviewed source studies
- 1,248 distinct reported-use terms
- 321 standardized indications
- 25 fields per record

TEMDB v1.2 incorporates 41 classification corrections. The 33 reports of gas-relieving effects are grouped under “Carminative” in the local category “Unclassified Symptoms and Effects”. Eight reports of enteritis or related inflammation are indexed under “Diseases of the digestive system” at chapter level because the sources did not specify a cause.

## Curation framework

TEMDB preserves source-reported terminology while adding standardized fields for comparative analysis.

- **Taxonomy:** accepted names and synonymy are resolved primarily with Plants of the World Online (POWO), with World Flora Online (WFO) as a secondary source; authorship is verified with the International Plant Names Index (IPNI); family placement follows APG IV for angiosperms. `accepted_species_without_authors` is the species-level key; `accepted_taxon_with_authors` is the full name at the resolved rank.
- **Reported use and standardized indication:** the wording reported in the original ethnobotanical source is retained as `reported_use`, while conceptually equivalent uses are harmonized in `standardized_indication`.
- **ICD-11:** human-use records are indexed with ICD-11-oriented labels (MMS, release 2026-01) where a correspondence is recorded. Therapeutic effects and unresolved uses are held in the local category “Unclassified Symptoms and Effects”; ethnoveterinary records are labeled “Animal diseases”. Labels are descriptive index terms stored without codes. The website's filter and result column use **Level 1** only; the full record card retains Levels 1–3 when available.
- **Consent statement:** `source_consent_statement` records what the source publication reports: “Participant consent stated”, “Ethics code or permission stated”, or “Not reported in source”. The last value must not be read as absence of consent.
- **Ethnobotanical descriptors:** plant parts, preparation methods, administration forms, and application methods use harmonized terminology adapted from Cook's Economic Botany Data Collection Standard.

## Website behavior

The interface intentionally does **not** list database records before a user starts a search or selects a filter. Geographic and bibliographic fields are also excluded from search and filter controls; they remain visible in the individual record detail card for provenance.

Search and filters currently cover:

- keyword search across taxonomic and traditional-use fields
- use type
- family
- genus
- accepted species
- standardized indication
- ICD-11 chapter / local category (Level 1)
- application method

Where a record contains more than one application-method label, comma-separated labels are treated as independent filter values (for example, `Internal, External` is indexed under both `Internal` and `External`).

## Repository files

- `index.html` — complete static web interface
- `temdb.db` — SQLite database used by the browser interface
- `Database_Logo.svg` — TEMDB logo
- `README.md` — repository documentation

The website runs entirely in the browser using SQL.js and is suitable for GitHub Pages; no server-side database is required.

## GitHub Pages

Place the four files above in the repository root. In GitHub, enable **Settings → Pages → Deploy from a branch**, then select the `main` branch and `/ (root)`.

Because browsers block some local file requests, opening `index.html` directly from Finder may not load `temdb.db`. For local testing, serve the folder through a simple local HTTP server.

## Data availability and citation

TEMDB v1.2 is archived on Zenodo under a **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. Individual records are freely searchable through this website; the complete structured dataset is available on reasonable request through Zenodo.

**Dataset DOI (v1.2):** 10.5281/zenodo.25427955

**All versions (resolves to the latest):** 10.5281/zenodo.20002970

Associated data paper:

*Turkish Ethnomedicinal Database: A Standardized Dataset of Medicinal Plant Use-Reports in Türkiye*

Please cite the TEMDB dataset and, where appropriate, the original source publication underlying an individual use-report.

To request the full workbook through Zenodo, describe your research or thesis project, explain why you need the complete dataset, and state how you will cite the database and the associated article and respect the ethical conditions in the source studies. The corresponding author reviews each request and may ask for clarification. Requests primarily intended to duplicate the database or present its contents as original work are declined. This review concerns access to the full file and preserves the rights granted under CC BY 4.0.

## Scope and responsible use

TEMDB v1.2 represents eligible peer-reviewed studies published between 2018 and 2020 and is not a comprehensive historical inventory of all ethnomedicinal knowledge in Türkiye. Database inclusion does not establish clinical efficacy, safety, or a recommendation for treatment.
