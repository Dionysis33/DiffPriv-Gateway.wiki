#  Research & Bibliography (By Athina)

##  Privacy Mapping & Sensitivity Analysis
Αυτός ο πίνακας ορίζει τις τεχνικές παραμέτρους για την εφαρμογή του μηχανισμού Laplace στα 4 NIST datasets του project.

| Dataset | Sensitive Column | Sensitivity ($\Delta f$) | Proposed $\epsilon$ | Research Basis |
| :--- | :--- | :--- | :--- | :--- |
| **fire.csv** | Final Priority | **1** | 1.0 | Standard Laplace |
| **salary.csv** | annual-salary | **100** | 0.5 | Strict Financial Privacy |
| **loans.csv** | loan_amnt | **98** | 1.0 | Utility/Privacy Balance |
| **adult.csv** | age | **73** | 1.2 | **Atlas Method** (Gao, 2025) |

> **Στρατηγική Atlas:** Για το `adult.csv`, επιλέχθηκε $\epsilon=1.2$ για την ηλικία ώστε να διατηρηθεί η ακρίβεια της κατανομής (Utility), ενώ οι υπόλοιπες στήλες θα προστατευτούν με αυστηρότερο θόρυβο βασισμένο στην έρευνα των Gao et al. (2025).

---

##  Ολοκληρωμένη Βιβλιογραφική Ανασκόπηση

### Ενότητα 1: Θεμέλια Διαφορικής Ιδιωτικότητας
* **Dwork, C. and Roth, A. (2014)** *The Algorithmic Foundations of Differential Privacy*. Foundations and Trends in Theoretical Computer Science.
* **Gao, J., et al. (2025)** 'Atlas: Ensuring Accuracy for Privacy-Preserving Federated IoT Applications', *ACM*.
* **Wang, Y., et al. (2024)** 'RASE: Risk-Aware Shuffling and Estimation for IoT Privacy', *IEEE*.

### Ενότητα 2: Ανοιχτό Λογισμικό & Στρατηγική
* **Li, X. et al. (2025)** 'Systematic literature review of commercial participation in open source software', *ACM TOSEM*.
* **Fogel, K. (2024)** *Producing Open Source Software: How to Run a Successful Free Software Project*.
* **Perez-Riverol, Y. et al. (2025)** 'Open-Source and FAIR Research Software', *Journal of Proteome Research*.

### Ενότητα 3: Ποιότητα Κώδικα & Εργαλεία
* **Yetiştiren, B. et al. (2023)** 'Evaluating the Code Quality of AI-Assisted Code Generation Tools', *arXiv*.
* **Chacon, S. and Straub, B. (2024)** *Pro Git*.
* **Matthes, E. (2023)** *Python Crash Course*. 3rd Edition.