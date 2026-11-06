# Misreading the Archive

An archival record can be physically preserved yet computationally obscured when errors in its machine-readable representation interfere with the discovery of historically significant information. This is one of the areas which prompted the project's creation. 

Utilizing [NARA](#nara-api), this project will ultimately offer a reproducible pipeline for the evaluation of OCR errors in digitized historical records and how these errors can propagate into named-entity extraction and historical relationship reconstruction. 

The metadata schema will follow the profile listed on [Data.gov](#nara-datagov).

## Research Questions

- How accurately does OCR preserve historically significant names, places, institutions, dates, and object identifiers?
- Which kinds of OCR errors cause downstream entity-extraction failures?
- Are historically meaningful relationships preserved after OCR and NLP processing?
- Which errors matter most to historical interpretation?

## Evaluation Framework

- Character Error Rate (CER)
- Word Error Rate (WER)
- Entity Recall
- Historical Relationship Preservation

## Status

Current Focus: [Candidate001](https://github.com/ashleybrookeblackwell/misreading-the-archive/blob/main/notebooks/01_baseline_ocr_evaluation.ipynb)

## Repository Structure

```
.
│   ├── data/
│   │   ├── ground_truth/
│   │   ├── processed/
│   │   ├── raw/
│   │   └── reference_material/
│   ├── docs/
│   │   ├── corpus_notes.md
│   │   ├── research_log.md
│   │   ├── candidate_001_historical_context.md
│   │   ├── historical_impact_codebook.md
│   │   └── research_protocol.md
│   ├── notebooks/
│   │   ├── 00_nara_api_exploration.ipynb
│   │   └── 01_baseline_ocr_evaluation.ipynb
│   ├── outputs/
│   │   ├── figures/
│   │   └── tables/
│   ├── src/
│   │   ├── evaluate_ocr.py
│   │   ├── extract_entities.py
│   │   └── nara_client.py
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Research Workflow

```mermaid
flowchart TD
    A["NARA archival image and provenance"]
    B["Independent human transcription"]
    C["Verify and lock reference"]
    D["Retrieve and preserve raw NARA OCR"]
    E["Protocol-defined alignment and normalization"]
    F["CER / WER evaluation"]
    G["Identify localized OCR error events"]
    H["Historical-context interpretation"]
    I["Historical-impact annotation"]
    J["Verified entity-and-relationship reference"]
    K["Run same NLP pipeline on reference and OCR"]
    L["Compare results and analyze degradation"]

    A --> B --> C
    A --> D
    C --> E
    D --> E
    E --> F --> G
    C --> H
    G --> I
    H --> I
    H -. "Evidence and verification" .-> J
    C --> J
    I --> K
    J --> L
    K --> L
```

# References

* <span id="nara-api">National Archives and Records Administration. (n.d.-a). *API for the National Archives Catalog*. GitHub. https://github.com</span>

* <span id="nara-datagov">National Archives and Records Administration. (n.d.-b). *National Archives Catalog and API*. Data.gov. https://data.gov</span>


---

**Ashley Blackwell** — Applied Data Scientist | Digital Humanities | Research Data & Visualization

[Portfolio](https://ashleybrookeblackwell.github.io) •
[LinkedIn](https://linkedin.com/in/ashleybrookeblackwell) •
[Hugging Face](https://huggingface.co/ablackwellb) •
[Tableau Public](https://public.tableau.com/app/profile/ablackwellb)
