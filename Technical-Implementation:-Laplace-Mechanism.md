# Technical Implementation: Laplace Mechanism

Η υλοποίηση του μηχανισμού Διαφορικής Ιδιωτικότητας (Differential Privacy) στο project βασίζεται στην προσθήκη θορύβου Laplace, βελτιστοποιημένη για δομές δεδομένων των SMEs.

## 1. Η Συνάρτηση `apply_laplace_mechanism`
Η λογική έχει απομονωθεί στο αρχείο `src/privacy_engine.py`. Η συνάρτηση εκτελεί τα εξής βήματα:

1. **Calculated Noise:** Παραγωγή θορύβου βάσει του $epsilon$ ($\epsilon$) και του $sensitivity$ ($\Delta f$).
2. **Clipping:** Περιορισμός των τιμών στα προκαθορισμένα όρια `min_val` και `max_val` για τη διατήρηση του Data Utility.
3. **Rounding:** Στρογγυλοποίηση στο πλησιέστερο ακέραιο (για business logic συνέπεια).

## 2. Μαθηματικό Υπόβαθρο
Ο θόρυβος υπολογίζεται από την κατανομή Laplace:
`Noise ~ Laplace(0, Δf / ε)`

Όπου:
- **Δf (Sensitivity):** Το εύρος της στήλης (max - min).
- **ε (Epsilon):** Το privacy budget (μικρότερο ε = περισσότερος θόρυβος).

## 3. Παράδειγμα Παραμετροποίησης (Fire Dataset)
Για τις δοκιμές μας στο `fire.csv`, χρησιμοποιήθηκαν οι εξής τιμές:
- **Column:** `Final Priority`
- **Sensitivity:** 3 (εύρος προτεραιότητας 0-3)
- **Epsilon:** 1.0 (ισορροπία μεταξύ προστασίας και χρηστικότητας)

---
> **Σημείωση:** Η ορθότητα της υλοποίησης επαληθεύεται αυτόματα μέσω της Unit Test Suite στο `tests/test_privacy_engine.py` (Βλ. σελίδα Quality Assurance).