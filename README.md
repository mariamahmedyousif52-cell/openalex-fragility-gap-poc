# Mapping the Fragility Gap: OpenAlex Health Research Funding Proof of Concept

**Author:** Mariam Ahmed Yousif Elsiddig, B.Pharm (Hons), MPH Candidate (University of Al-Gezira, Sudan)  
**ORCID:** [0000-0003-4206-9703](https://orcid.org/0000-0003-4206-9703)  
**Purpose:** Lightweight, cloud-first proof of concept supporting a proposal for OpenAlex's *Global Landscape Analysis of Health Research Funding* call (2027).

---

## Why This Prototype Exists
This notebook tests a low-bandwidth, reproducible workflow (**Google Colab + OpenAlex REST API + Apache Parquet + DuckDB**) across **657,998** Health Sciences works (2016–2026) in 8 countries—comparing four World Bank Fragile and Conflict-Affected Situations (**Sudan, Yemen, Syria, Somalia**) against three stable LMIC peers (**Kenya, Ghana, Jordan**) and one HIC benchmark (**Canada**)—plus a 200-work data-quality audit for Sudan (2020–2026).

![OpenAlex Health Funding Metadata Coverage: Conflict vs. Stable Settings](fragility_gap_poc.png)

---

## Live Findings (Queried December 31, 2026 via `awards.id:!null`)

| Setting Group | Countries | Health Works (2016–2026) | Works with Award Metadata | Weighted Coverage |
| :--- | :---: | :---: | :---: | :---: |
| **Peaceful / Stable (HIC Benchmark)** | 1 (CA) | 540,224 | 114,990 | **21.29%** |
| **Peaceful / Stable (LMIC Peers)** | 3 (KE, GH, JO) | 86,982 | 18,287 | **21.02%** |
| **Conflict-Affected (FCS)** | 4 (SD, YE, SY, SO) | 30,792 | 1,957 | **6.36%** |

* **Not simply North vs. South — a Conflict Penalty:** Stable LMIC peers average **21.02%** award-metadata coverage—nearly matching Canada (**21.29%**) and exceeding conflict-affected countries (**6.36%**) by **3.31×**. Neighboring Kenya (**31.53%**) sits **4.11×** higher than Sudan (**7.68%**).

---

## Three Data-Quality Observations for OpenAlex (Sudan 200-Work Audit)
Auditing 200 funded Sudan Health Sciences works (2020–2026) surfaced **1,412** award links (**7.06 award links per work**):

1. **Clean Linked Records, Massive Unlinked Tail:** Records linked to OpenAlex's `awards` entity showed **0.0%** missing `award_id` and **0.0%** missing `funder_name`, confirming strong schema integrity for linked grants—yet **92.32%** (11,762 / 12,740) of Sudan's health works have no linked award metadata at all.
2. **Parent–Child Funder Double Counting:** The top 10 funders in the Sudan sample simultaneously list **U.S. Department of Health and Human Services (55)**, **National Institutes of Health (84)**, and **National Institute on Aging (81)**—nested entities within the same hierarchy. Global funding landscapes must apply ROR/funder hierarchy deduplication to avoid inflating totals.
3. **Global Consortium Dominance & Local Blind Spots:** All top 10 recorded funders for Sudan are Global North agencies (NIH, NIA, Wellcome Trust, MRC, JSPS, Gates Foundation, HHS, NIHR, European Commission, FCT Portugal), with zero African, MENA, Arabic-language, or UN/humanitarian funders (e.g., WHO, UNICEF) appearing in the top 10. Coupled with 7.06 awards/work, this suggests recorded funding in fragile states is heavily driven by multi-country mega-consortia rather than direct local grants—motivating our full proposal's fractional counting, authorship-position, and raw-acknowledgment audit design.

---

## How to Reproduce
1. Open [`openalex_fragility_gap_poc.ipynb`](openalex_fragility_gap_poc.ipynb) in Google Colab.
2. Update `EMAIL` to your own polite-pool email address and run the cell (~25 seconds, no bulk local download required).
