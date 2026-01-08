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
    * **Algorithme retenu :** Random Forest (vs Logistic Regression).
    * **Précision :** 90.2%
    * **Precision Score (Target 1) :** 89.57%

---

## ⚙️ Architecture Technique (ELT)

Ce projet déploie une architecture "Medaillon" (Bronze/Silver/Gold) pour garantir l'intégrité des données tout au long du pipeline.

* **Ingestion :** Extraction des données brutes depuis Kaggle vers **PostgreSQL (Neon)**.
* **Transformation (Python/Pandas) :**
    * *Bronze :* Stockage immuable (Raw).
    * *Silver :* Nettoyage, typage, gestion des NaN.
    * *Gold :* Encodage (One-Hot), Feature Engineering (Ratios Dette/Revenu) pour le ML.
* **Visualisation :** **Power BI** connecté en DirectQuery.

![Architecture Pipeline](Image/Pipeline_Projet_BankingRisk.png)

---

## 🛠️ Installation et Utilisation

Cloner le projet :
```bash
git clone [https://github.com/Nico-Jedha/Projet-Banking-Risk.git](https://github.com/Nico-Jedha/Projet-Banking-Risk.git)

---

## 📂 Structure du Projet

```bash
📦 projet-banking-risk
│
├── 📂 data/
│   ├── raw/          # Datasets bruts (ne pas modifier)
│   └── processed/    # Datasets nettoyés (Silver layer)
│
├── 📓 notebooks/
│   └── Loan_Final_Project.ipynb  # Pipeline complet : Cleaning, EDA, ML
│
├── 📊 dashboard/
│   └── PBI - Loan Approval Analysis.pbix  # Dashboard Power BI final
│
├── 📝 report/
│   └── Presentation_Projet.pptx  # Support de présentation
│
├── 📄 requirements.txt # Dépendances Python (pandas, scikit-learn, psycopg2, etc.)
└── 📄 README.md