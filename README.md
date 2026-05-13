# Business Analytics — Target Company Research

Project repository for structured target-company research used in business analytics, M&A screening, and investment diligence.

## Purpose
- Provide a repeatable, auditable process and data artifacts to identify and shortlist target companies.
- Preserve raw evidence, apply validation rules, and produce narrative reports and structured outputs for downstream analysis.

## Structure
- `methodology.md` — research approach, step-by-step processes, and deliverable definitions
- `qualification_criteria.md` — inclusion/exclusion rules, scoring rubric, and decision thresholds
- `data_validation.md` — validation checks, data quality rules, and automated tests
- `research_limitations.md` — known limits, assumptions, and mitigation notes
- `source_references.md` — canonical citation log and link tracking for all sources used
- `reports/` — final written reports (executive summary, recommendations, comparative analysis)
- `raw_research/` — raw notes, clipped articles, transcripts, and unedited captures (preserve provenance)
- `outputs/` — structured deliverables and datasets (e.g., `master_company_database.xlsx`)
- `assets/` — images, logos, figures, and other media used in reports
- `submission_readme.md` — instructions for packaging and submitting deliverables

## Conventions and Best Practices
- Filenames: use `YYYYMMDD_source_topic.md` or `companyname_notes.md` for raw captures
- Versioning: never overwrite raw research; create edited copies or use `outputs/` for cleaned data
- Sources: always include source URL, access date, and collector initials in raw notes
- Tagging: use `#financials`, `#legal`, `#market`, etc., in notes to enable quick filtering
- Assets: keep originals in `assets/original/` and optimized copies in `assets/for_reports/`

## Quick Workflow
1. Read `methodology.md` and confirm scoring rules in `qualification_criteria.md`.
2. Add raw captures to `raw_research/` following filename conventions and tagging.
3. Run validation checks described in `data_validation.md` and fix data quality issues.
4. Export cleaned datasets to `outputs/` and update `source_references.md`.
5. Draft narratives in `reports/` and attach figures from `assets/`.

## Starter Files and Next Steps
- `raw_research/README.md` — guidance for collecting and naming raw captures
- `assets/README.md` — guidance for storing and optimizing media
- Consider adding templates for raw entries and report sections (PR welcome)

## Contact and Contribution
Contributions, issues, and suggestions: open a PR or issue in this repo. Maintain clear changelogs and small atomic commits.

---
Generated: expanded structure and conventions to improve reproducibility and handoff.
