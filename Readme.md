# 🏦 Optimisation du Risque Bancaire : Comparatif Stratégique Inde vs USA

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📖 Résumé Exécutif

**Le Problème :** Une banque indienne majeure refuse 40% des demandes de prêts, freinant sa croissance dans un contexte économique porteur (+6.2% de PIB), faute de données historiques fiables pour évaluer le risque.

**La Solution :** Une approche par "Transfer Learning" métier. Analyse d'un marché mature (USA - 80% de remboursement) pour identifier les variables clés du défaut de paiement et calibrer un modèle prédictif applicable à l'Inde.

> **Impact Clé :** Modèle prédictif atteignant **90% de précision**, permettant de sécuriser l'octroi de crédit et de proposer une tarification ajustée au risque.

---

## 📊 Résultats Clés & Insights Métier

L'analyse exploratoire et la modélisation ont permis de dégager trois axes stratégiques :

1.  **Corrélation Score/Risque :** Aux USA, les clients "Risky" paient jusqu'à 20% d'intérêts. Ce *Risk-Based Pricing* est absent en Inde et doit être implémenté.
2.  **Facteurs de Solvabilité :** La durée du prêt est critique. Les prêts courts (< 6 ans) présentent un meilleur taux de remboursement.
3.  **Performance du Modèle :**
    * **Algorithme retenu :** Logistic Regression vs Random Forest.
    * **Accuracy :** 88.33% < Random Forest 90.2%
    * **Precision Score :** 90.06% > Random Forest 89.57%

---

## ⚙️ Architecture Technique (ELT)

Ce projet déploie une architecture "Medaillon" (Bronze/Silver/Gold) pour garantir l'intégrité des données tout au long du pipeline.

* **Ingestion :** Extraction des données brutes depuis Kaggle vers **PostgreSQL (Neon)**.
* **Transformation (Python/Pandas - PBI/DAX) :**
    * *Bronze (raw):* Stockage immuable.
    * *Silver (clean):* Nettoyage, typage, gestion des NaN.
    * *Gold (ready for ML):* Encodage (One-Hot), Feature Engineering (Ratios Dette/Revenu).
* **Visualisation :** **Power BI** connecté en DirectQuery.

![Architecture Pipeline](Image/Pipeline_Projet_BankingRisk.png)

---

## 💻 Méthodologie et Transformations (ELT)

* **Phase 1 : Nettoyage et Feature Engineering** 

* Avant l'analyse, les données ont subi un traitement rigoureux (Script Python) :
    * Nettoyage Standard :  
        * Suppression des espaces (strip), correction des types (ID en string).
    * Création de segments (Binning) :  
        * Âge : <25, <35, <49, <60, >=60.  
        * Montant du prêt : Segments de <9k$, 9-15k$, 15-21k$, >21k$+.  
    * Calcul de Ratios :  
        * debt_to_income_rating classé en 4 niveaux (Excellent <20% à Danger >43%).
    * Harmonisation des Scores de Crédit :  
        * Mapping du Score CIBIL (Inde) pour qu'il soit comparable aux standards FICO (USA).
* **Phase 2 : Modélisation (Machine Learning)**

* Objectif : Entraîner un modèle supervisé pour automatiser la décision d'approbation.
    * Algorithmes testés : Régression Logistique vs Random Forest.
    * Processus : Entraînement sur les profils USA (Risque avéré) pour prédire les décisions sur le marché Indien.

---
## 🛠️ Installation et Utilisation

Cloner le projet :
```bash
git clone [https://github.com/Nico-Jedha/Projet-Banking-Risk.git](https://github.com/Nico-Jedha/Projet-Banking-Risk.git)
```
---

## 📂 Structure du Projet
```bash
📦 projet-banking-risk
│
├── 📂 Dataset/
│       ├── raw/          # Datasets bruts (ne pas modifier)
│       │   ├── loan_approval_raw.csv
│       │   └── loan_confirmation_raw.csv
│       └── processed/    # Datasets nettoyés (Silver layer)
│           ├── loan_approval_clean.csv
│           └── loan_confirmation_clean.csv
│
├── 📷 Image/ 
│       └── Screenshot from Notebook-EDA 
│
├── 📓 Notebook/
│       └── Loan_Final_Project.ipynb  # Pipeline complet : Cleaning, EDA, ML
│
├── 📊 Dashboard/
│       └── Loan_Dashboards_final.pbix  # Dashboard Power BI final
│
├── 📝 Report/
│       └── Fullstack_Jedha_DataAnalysis_Report_BankingRisk_Loan_Projet.pdf  # Support de présentation format PDF
│       └── Fullstack_Jedha_DataAnalysis_Report_BankingRisk_Loan_Project.mp4 # Support de présentation format Video
│
└── 📄 Readme.md