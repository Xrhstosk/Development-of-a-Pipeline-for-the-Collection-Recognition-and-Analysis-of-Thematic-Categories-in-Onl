# End-to-End Multi-Source Open Data & Local LLM Pipeline for Urban Public Space Safety Assessment

An automated, privacy-preserving data engineering, NLP, and Edge AI pipeline designed to evaluate urban public space safety across 22 central neighborhoods in **Athens** and **Thessaloniki**, Greece. 

This project bridges the gap between objective municipal infrastructure and citizens' subjective safety perceptions by fusing social media discourse, geospatial infrastructure data, unsupervised machine learning, and local Large Language Model (LLM) reasoning.

---

## Key Features & Pipeline Architecture

1. **Memory-Efficient Data Ingestion (`reddit_dump_extractor.py`)**
   * Processes **95,000+ raw JSONL records** from Greek Reddit communities (`r/greece`, `r/thessaloniki`) using line-by-line stream parsing (`<50MB` RAM footprint) and domain-specific security lexicons, isolating **2,541 relevant citizen reports**.
   * Retrieves **16,000+ geospatial nodes** (police stations, hospitals, street lighting, parks) from **OpenStreetMap** via the **Overpass API** with local CSV caching, alongside **100+ public space reviews** from **Google Places**.

2. **Greek NLP Preprocessing & Topic Modeling (`reddit_pipeline_v1.py`)**
   * Handles Greek inflectional morphology, noisy social media text, and encoding inconsistencies (`utf-8-sig`) using Regex sanitization, accent stripping, custom stopword filtering (120+ terms), and rule-based Greek stemming via **NLTK**.
   * Trains an unsupervised **Latent Dirichlet Allocation (LDA)** model (**Scikit-Learn**) to extract 4 latent safety dimensions: *Economic & State Measures*, *Police Presence & Action*, *Broader Social Issues*, and *Personal Fear & Nighttime Experience*.

3. **Context-Aware Rule-Based Geocoding**
   * Maps unstructured text to **22 target neighborhoods** (15 in Athens, 7 in Thessaloniki) using stem-based regex patterns and contextual disambiguation filters, assigning spatial centroids (`Latitude`/`Longitude`).

4. **Local Edge AI Safety Analyst (`llm_local_safety_predictor.py`)**
   * Runs **Llama 3.2 (3B)** completely offline via **Ollama**—guaranteeing 100% data privacy (GDPR-compliant) and zero cloud API costs.
   * Uses constrained prompting and enforced structured output (`format="json"`) to synthesize complaint volume, LDA topic distributions, and infrastructure density into automated **Safety Risk Scores (1–100)**, trend forecasts, and urban policy recommendations.

5. **Interactive GIS & Statistical Visualization (`generate_master_multisource_maps.py`, `generate_thesis_charts.py`)**
   * Generates multi-layered interactive HTML maps (**Folium / Leaflet.js**) featuring toggleable layers for public spaces, emergency infrastructure, and AI intelligence popups.
   * Exports high-resolution (300 DPI) statistical visualizations (**Matplotlib / Seaborn**) to support urban infrastructure gap analysis.

---

## Tech Stack

* **Language:** Python 3.11+
* **Data Processing:** Pandas, NumPy, Regex, JSONL Stream Parsing
* **NLP & Machine Learning:** NLTK, Scikit-Learn (`CountVectorizer`, `LatentDirichletAllocation`)
* **Local Generative AI:** Ollama Python SDK, Llama 3.2 (3B)
* **Geospatial & Mapping:** OpenStreetMap (Overpass API), Folium, Leaflet.js
* **Data Visualization:** Matplotlib, Seaborn

---

## Repository Structure

```text
├── reddit_dump_extractor.py              # Stream-parses raw Reddit JSONL dumps using security lexicons
├── reddit_pipeline_v1.py                 # Greek NLP cleaning, LDA topic modeling & rule-based geocoding
├── llm_local_safety_predictor.py         # Local Llama 3.2 inference for risk scoring & policy suggestions
├── generate_master_multisource_maps.py   # Builds multi-layered interactive Folium GIS maps
├── generate_thesis_charts.py             # Produces 300 DPI statistical figures
├── master_map_athens.html                # Interactive Master GIS map for Athens
├── master_map_thessaloniki.html          # Interactive Master GIS map for Thessaloniki
└── data/                                 # Processed CSV datasets & LLM forecast reports

Quick Start
Install dependencies:

Bash
pip install pandas numpy nltk scikit-learn folium matplotlib seaborn ollama
Ensure Ollama & Llama 3.2 are running locally:

Bash
ollama pull llama3.2
ollama serve
Run the pipeline stages sequentially:

Bash
python reddit_dump_extractor.py
python reddit_pipeline_v1.py
python llm_local_safety_predictor.py
python generate_master_multisource_maps.py
python generate_thesis_charts.py
