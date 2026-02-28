# Technical Architecture & System Overview (Τεχνική Αρχιτεκτονική)

## 1. System Overview (Επισκόπηση Συστήματος)
Το **DiffPriv-Gateway** λειτουργεί ως **Middleware** (ενδιάμεσο λογισμικό) ανάμεσα στα **Raw SME Datasets** (πρωτογενή δεδομένα) και στα **Analytics Tools**. Διασφαλίζει ότι οι επιχειρήσεις μπορούν να εξάγουν στατιστική πληροφορία χωρίς να παραβιάζουν το **GDPR**, χρησιμοποιώντας τεχνικές **Differential Privacy**.


---

## 2. Core Components (Κύρια Συστατικά)

### A. Data Loader (Μηχανισμός Φόρτωσης)
* **Function**: Διαχειρίζεται το **CSV parsing** και το **validation** των δεδομένων.
* **Validation**: Ελέγχει αν τα δεδομένα είναι στη σωστή μορφή πριν εφαρμοστεί ο θόρυβος.

### B. Privacy Engine (Μηχανή Ιδιωτικότητας)
Η καρδιά του συστήματος όπου εφαρμόζονται οι μαθηματικοί μηχανισμοί:
* **Laplacian Mechanism**: Προσθήκη θορύβου για αριθμητικά ερωτήματα (π.χ. μέσος όρος μισθών).
* **Gaussian Mechanism**: Χρήση για πιο σύνθετα στατιστικά μοντέλα με διαφορετικό **Privacy/Utility trade-off**.

### C. Output Module (Μονάδα Εξαγωγής)
* **Function**: Παραγωγή **Differentially Private Reports**.
* **Outcome**: Τα αποτελέσματα είναι πλέον "θωρακισμένα" ενάντια σε **Re-identification attacks** (επιθέσεις ταυτοποίησης).

---

## 3. Privacy Budget - $\epsilon$ (Προϋπολογισμός Ιδιωτικότητας)
Η παράμετρος **Epsilon ($\epsilon$)** είναι το "νόμισμα" της ιδιωτικότητας μας:
* **Strict Budget Tracking**: Το σύστημα παρακολουθεί την κατανάλωση του $\epsilon$ σε κάθε ερώτημα (**Query**).
* **Privacy Loss Prevention**: Αν το όριο εξαντληθεί, το Gateway μπλοκάρει περαιτέρω ερωτήματα για να αποτρέψει τη διαρροή πληροφοριών (**Data Leakage**).

---
*Document Class: Technical Specification*
*Status: Initial Draft (Waiting for Datasets)*
