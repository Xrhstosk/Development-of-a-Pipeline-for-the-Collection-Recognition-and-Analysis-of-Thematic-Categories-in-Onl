#Ανάπτυξη Pipeline Συλλογής, Αναγνώρισης και Ανάλυσης Θεματικών Κατηγοριών σε Online Δεδομένα Δημόσιων Χώρων
Αυτή η εργασία είναι ένα ολοκληρωμένο Pipeline Δεδομένων και Τεχνητής Νοημοσύνης (Data & NLP Pipeline) στην Python. Ο αντικειμενικός της σκοπός είναι ακαδημαϊκός και κοινωνικός: μελετά την αντίληψη της ασφάλειας στον αστικό ιστό (εστιάζοντας στην Αθήνα και τη Θεσσαλονίκη) συνδυάζοντας για πρώτη φορά αντικειμενικά χωρικά δεδομένα (υποδομές) με υποκειμενικά κοινωνικά δεδομένα (απόψεις πολιτών στο διαδίκτυο).
Αν έπρεπε να την εξηγήσεις σε έναν τρίτο (π.χ. σε έναν συμφοιτητή ή στον καθηγητή), η εργασία χωρίζεται σε 3 βασικά στάδια:

Στάδιο 1: Συλλογή Χωρικών Δεδομένων (Spatial Data Ingestion)
Το πρώτο βήμα είναι η χαρτογράφηση της πόλης. Ο κώδικας επικοινωνεί αυτόματα με το OpenStreetMap API (Overpass QL).
Ορίζουμε ένα γεωγραφικό "κουτί" (Bounding Box) γύρω από την Αθήνα και τη Θεσσαλονίκη και τραβάμε όλες τις κρίσιμες υποδομές που επηρεάζουν την ασφάλεια και την ποιότητα ζωής:
Υποδομές Ασφάλειας: Αστυνομικά τμήματα, Πυροσβεστικοί σταθμοί.
Υποδομές Υγείας: Νοσοκομεία, Φαρμακεία.
Αστικός Εξοπλισμός / Ζωντανά Σημεία: Πάρκα, στάσεις λεωφορείων (που υποδηλώνουν κίνηση κόσμου και φωτισμό), τουριστικά αξιοθέατα, ακόμα και παγκάκια.
Το αποτέλεσμα: Ο κώδικας καθαρίζει τα κενά ονόματα, κατηγοριοποιεί τις υποδομές και τις αποθηκεύει σε έναν δομημένο πίνακα (CSV) με τις ακριβείς συντεταγμένες τους (Latitude/Longitude).

Στάδιο 2: Συλλογή Κοινωνικών Δεδομένων & NLP Καθαρισμός
Εδώ μπαίνει το κομμάτι του "συναισθήματος" και της εμπειρίας των πολιτών. Μαζεύουμε κείμενα από το Reddit (r/greece, r/thessaloniki) και κριτικές από το Google Places API που περιέχουν εμπειρίες πολιτών (π.χ. για εγκληματικότητα, σκοτεινούς δρόμους, φόβο το βράδυ).
Επειδή το κείμενο στο ίντερνετ είναι "βρώμικο" (έχει slang, σημεία στίξης, συνδέσμους), εφαρμόζουμε Επεξεργασία Φυσικής Γλώσσας (NLP) με τη βιβλιοθήκη NLTK:
Μετατρέπουμε όλα τα γράμματα σε πεζά.
Αφαιρούμε links και σημεία στίξης.
Stop-words removal: Πετάμε τις λέξεις που δεν προσφέρουν νόημα (π.χ. "και", "το", "αλλά", "μέσα").
Το αποτέλεσμα: Αν ένα post έλεγε "Η κατάσταση στο Μεταξουργείο είναι επικίνδυνη! Δεν έχει φώτα και φοβάμαι.", ο κώδικας το μετατρέπει σε: κατάσταση μεταξουργείο επικίνδυνη φώτα φοβάμαι. Κρατάμε δηλαδή μόνο την καθαρή πληροφορία.

Στάδιο 3: Σύνθεση & Ανάλυση (Topic Modeling & Mapping)
Αυτό είναι το τελικό στάδιο όπου ενώνονται τα δύο προηγούμενα.
Θεματική Ανάλυση (LDA - Topic Modeling): Ρίχνουμε τα καθαρισμένα κείμενα σε έναν αλγόριθμο Μηχανικής Μάθησης. Ο αλγόριθμος διαβάζει τις λέξεις και ομαδοποιεί τα παράπονα των πολιτών σε "Θέματα" (π.χ. Θέμα 1: Κακός φωτισμός/Δήμος, Θέμα 2: Κλοπές/Αστυνομία).
Οπτικοποίηση (Geospatial Mapping): Με τη βιβλιοθήκη Folium, δημιουργούμε έναν διαδραστικό ψηφιακό χάρτη (HTML). Πάνω σε αυτόν τον χάρτη τοποθετούμε τις υποδομές από το Στάδιο 1 και τις χρωματίζουμε ανάλογα με τα παράπονα των πολιτών από το Στάδιο 2.

Οι Βιβλιοθήκες που χρησιμοποιούνται (Το Τεχνικό Stack)
Για να τρέξει αυτό το project, βασίζεται σε 4 πυλώνες της Python:
requests: Για να μιλάει ο κώδικας με το internet και τα APIs της Google και του OpenStreetMap.
pandas: Ο εγκέφαλος της διαχείρισης δεδομένων. Οργανώνει τα πάντα σε πίνακες και κάνει τις μαζικές διορθώσεις.
nltk: Η βιβλιοθήκη της Τεχνητής Νοημοσύνης που αναλαμβάνει να καταλάβει και να καθαρίσει την ελληνική γλώσσα.
folium: Η βιβλιοθήκη που μετατρέπει τις συντεταγμένες σε ζωντανό, διαδραστικό χάρτη για τον browser
---------------------------------------------------------------------------------------------------------------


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
