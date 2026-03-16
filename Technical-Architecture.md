#  Technical Architecture & System Overview

Το **DiffPriv-Gateway** λειτουργεί ως ένα ασφαλές Middleware (ενδιάμεσο λογισμικό) που παρεμβάλλεται μεταξύ των ευαίσθητων δεδομένων των SMEs και των εργαλείων ανάλυσης. Διασφαλίζει τη συμμόρφωση με τον GDPR μέσω της εφαρμογής μαθηματικά αποδείξιμης Διαφορικής Ιδιωτικότητας (Differential Privacy).

---

## 1. Modular System Architecture
Μετά την ολοκλήρωση της Φάσης 2 (#10), το σύστημα έχει μετατραπεί σε modular αρχιτεκτονική, διαχωρίζοντας τη λογική (logic) από την εκτέλεση (orchestration).

### A. Privacy Engine (`src/privacy_engine.py`)
Η "καρδιά" του συστήματος. Περιλαμβάνει:
* **Laplacian Mechanism:** Προσθήκη θορύβου βάσει Sensitivity ($\Delta f$) και Privacy Budget ($\epsilon$).
* **Constraint Layer:** Υλοποίηση **Clipping** και **Rounding** για τη διασφάλιση του Data Utility.

### B. Entry Point (`main.py`)
Ο ενορχηστρωτής του Pipeline που αναλαμβάνει τη φόρτωση των δεδομένων, την κλήση της μηχανής και την παραγωγή του προστατευμένου output.

---

## 2. Project Structure (Φάκελοι & Αρχεία)
Η οργάνωση του repository ακολουθεί τα πρότυπα παραγωγής (Production-Ready):

```text
DiffPriv-Gateway/
├── src/
│   ├── __init__.py          # Recognition ως Python Package
│   └── privacy_engine.py    # Core Differential Privacy Logic
├── tests/
│   └── test_privacy_engine.py # Automated Unit Tests (QA)
├── data/
│   └── fire.csv             # SME Sample Dataset
├── main.py                  # Κεντρικό σημείο εκτέλεσης
└── requirements.txt         # Dependencies (pandas, numpy, diffprivlib)
