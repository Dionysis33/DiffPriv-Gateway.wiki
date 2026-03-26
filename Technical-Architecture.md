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

---

## 3. Known Limitations (Current MVP Scope)
Για τη διασφάλιση της διαφάνειας του MVP και την ευθυγράμμιση με το τρέχον στάδιο ανάπτυξης, καταγράφονται οι εξής περιορισμοί:

* **Manual Sensitivity Identification:** Ο υπολογισμός της ευαισθησίας ($\Delta f$) πραγματοποιείται χειροκίνητα βάσει του profiling των δεδομένων (π.χ. $Max - Min$ για αριθμητικά πεδία). Το MVP δεν ενσωματώνει ακόμα μηχανισμό αυτοματοποιημένου discovery.
* **Static Privacy Budgeting:** Το $\epsilon$ ορίζεται ανά dataset και παραμένει στατικό κατά τη διάρκεια του session. Η δυναμική ανακατανομή του budget (adaptive budgeting) αποτελεί στόχο για επόμενες εκδόσεις.
* **SME-Specific Constraints:** Ο μηχανισμός είναι βελτιστοποιημένος για tabular δεδομένα μικρομεσαίων επιχειρήσεων και συγκεκριμένα datasets (Adult, Loans, Salary).

## 4. Privacy / Utility Trade-off
Η εφαρμογή Διαφορικής Ιδιωτικότητας συνεπάγεται μια εγγενή ανταλλαγή (trade-off) μεταξύ της στάθμης προστασίας και της χρησιμότητας των δεδομένων:

* **Atlas Framework (Gao et al. 2025):** Ακολουθώντας τη μεθοδολογία Atlas, το σύστημα επιτυγχάνει ισορροπία ρυθμίζοντας την παράμετρο $\epsilon$ ώστε η στατιστική ακρίβεια (Accuracy) να παραμένει εντός ορίων για επιχειρηματική ανάλυση.
* **High Privacy (Low $\epsilon$):** Αυξημένος θόρυβος Laplace, μέγιστη προστασία από επανταυτοποίηση, αλλά χαμηλότερο Utility Score.
* **Low Privacy (High $\epsilon$):** Λιγότερος θόρυβος, υψηλή χρησιμότητα αποτελεσμάτων, αλλά μειωμένο περιθώριο ιδιωτικότητας.

---

## 5. Sensitivity ($\Delta f$) & Data Utility Impact
Η ποιότητα του παραγόμενου output εξαρτάται άμεσα από τη φύση των δεδομένων:

* **Παράδειγμα Υψηλής Ευαισθησίας (`salary.csv`):** Λόγω του μεγάλου εύρους τιμών στους μισθούς, η $\Delta f$ είναι υψηλή. Αυτό απαιτεί αναλογικά περισσότερο θόρυβο για να προστατευτούν οι ακραίες τιμές (outliers), επηρεάζοντας το Utility.
* **Παράδειγμα Χαμηλής Ευαισθησίας (`adult.csv`):** Σε πεδία όπως η ηλικία ή δημογραφικά στοιχεία με μικρό εύρος, η χαμηλή ευαισθησία επιτρέπει τη διατήρηση υψηλού Utility Score (>90%) ακόμα και με αυστηρές ρυθμίσεις ιδιωτικότητας.

## 6. Future Directions (Post-MVP)
* **Automated Sensitivity Discovery:** Αυτοματοποίηση του υπολογισμού του $\Delta f$ μέσω στατιστικής ανάλυσης του dataset.
* **Adaptive Epsilon Scaling:** Δυναμική προσαρμογή του privacy budget ανάλογα με τον αριθμό και το είδος των queries.
* **Privacy-Preserving Visualizer:** Ενσωμάτωση dashboard για την απεικόνιση του privacy loss σε πραγματικό χρόνο.