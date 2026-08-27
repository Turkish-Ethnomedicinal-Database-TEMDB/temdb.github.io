# TEMDB — Turkish Ethnomedicinal Database

Official GitHub Pages interface for the **Turkish Ethnomedicinal Database (TEMDB)**.

TEMDB is a curated and standardized resource of medicinal plant and ethnoveterinary use-reports documented in peer-reviewed ethnobotanical studies conducted in Türkiye.

## Current release

**TEMDB v1.0 — 2018–2020**

- 4,384 use-reports
- 826 accepted species
- 361 genera
- 98 families
- 37 peer-reviewed source studies
- 697 distinct reported-use terms
- 226 standardized indications

## Curation framework

TEMDB preserves source-reported terminology while adding standardized fields for comparative analysis.

- **Taxonomy:** accepted names, synonymy, authorship, and nomenclatural records are reviewed using Plants of the World Online (POWO), World Flora Online (WFO), and the International Plant Names Index (IPNI); family placement follows APG IV.
- **Reported use and standardized indication:** the wording reported in the original ethnobotanical source is retained as `disease_reported`, while conceptually equivalent uses are harmonized in `disease_standardized`.
- **ICD-11:** medicinal indications are linked to the International Classification of Diseases, 11th Revision where applicable. The website's ICD-11 filter and result column use **Level 1** only; the full record card retains Levels 1–3 when available.
- **Ethnobotanical descriptors:** plant parts, preparation methods, administration forms, and application methods use harmonized terminology adapted from Cook's Economic Botany Data Collection Standard.

## Website behavior

The interface intentionally does **not** list database records before a user starts a search or selects a filter. Geographic and bibliographic fields are also excluded from search and filter controls; they remain visible in the individual record detail card for provenance.

Search and filters currently cover:

- keyword search across taxonomic and traditional-use fields
- use category
- family
- genus
- accepted species
- standardized indication
- ICD-11 Level 1 class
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

TEMDB v1.0 is archived on Zenodo under a **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

**Dataset DOI:** 10.5281/zenodo.20002971

Associated data paper:

*Turkish Ethnomedicinal Database (TEMDB): A Standardized Dataset of Medicinal Plant Use-Reports in Türkiye*

Please cite the TEMDB dataset and, where appropriate, the original source publication underlying an individual use-report.

## Scope and responsible use

TEMDB v1.0 represents eligible peer-reviewed studies published between 2018 and 2020 and is not a comprehensive historical inventory of all ethnomedicinal knowledge in Türkiye. Database inclusion does not establish clinical efficacy, safety, or a recommendation for treatment.
