# 🔎 Focus Dataiku – Pipeline ESG & Double Matérialité (CSRD)

Ce projet met en avant l’utilisation de **Dataiku DSS** comme **brique centrale d’un pipeline ESG complet**, depuis l’exploration des données jusqu’à la restitution décisionnelle dans Power BI, en passant par le scoring et la double matérialité.

L’objectif n’est pas uniquement de produire des scores ESG, mais de **structurer une chaîne analytique robuste, explicable et exploitable dans un contexte CSRD**.

---

## 🎯 Rôle de Dataiku dans le projet

Dataiku est utilisé comme **plateforme d’orchestration data & analytics**, avec quatre rôles clés :

1. **Structuration et fiabilisation des données ESG**
2. **Calcul des scores ESG (E, S, G, Global)**
3. **Construction des indicateurs de matérialité (impact & risque financier)**
4. **Préparation des datasets prêts à l’analyse décisionnelle (Power BI)**

---

## 🧱 Architecture Dataiku (vue logique)

**Sources**
- Datasets ESG multi-axes (Environnement, Social, Gouvernance)
- Données financières (revenus, intensités, risques)
- Données catégorielles (secteurs, pays, entreprises)

⬇️

**Dataiku Flow**
- Nettoyage & normalisation
- Agrégations métier
- Calculs de scores
- Segmentation & matérialité

⬇️

**Sorties**
- Dataset ESG agrégé (1 ligne = 1 entreprise)
- Dataset Double matérialité (performance vs risque)
- Datasets prêts pour Power BI (modèle analytique)

---

## 🧹 Préparation & qualité des données (Dataiku Recipes)

Dans Dataiku, plusieurs recettes sont utilisées pour garantir la qualité et la cohérence :

- **Nettoyage**
  - gestion des valeurs manquantes
  - contrôle des plages de valeurs (scores normalisés 0–1)
- **Standardisation**
  - homogénéisation des indicateurs ESG
  - mise à l’échelle pour comparabilité inter-secteurs
- **Agrégation métier**
  - regroupement par entreprise
  - consolidation multi-indicateurs

👉 Objectif : **éviter toute logique “boîte noire”** et garantir une lecture claire des scores.

---

## 📊 Calcul des scores ESG dans Dataiku

Les scores sont calculés **avant toute visualisation**, directement dans le pipeline Dataiku :

- **Score E (Environnement)**
- **Score S (Social)**
- **Score G (Gouvernance)**
- **Score ESG Global**

Chaque score repose sur :
- des indicateurs explicites
- des pondérations contrôlées
- une logique reproductible

👉 Le calcul dans Dataiku permet :
- traçabilité
- auditabilité
- indépendance vis-à-vis de l’outil de restitution

---

## ⚖️ Double matérialité : approche Dataiku

La double matérialité est construite autour de deux axes :

### 1️⃣ Matérialité d’impact (performance ESG)
- basée sur le **score ESG Global**
- reflète la maturité ESG intrinsèque de l’entreprise

### 2️⃣ Matérialité financière (risque)
- basée sur un **Financial Risk Score**
- reflète l’exposition économique aux enjeux ESG

Ces deux axes sont **croisés dans Dataiku**, puis exportés sous forme de variables prêtes à l’analyse :
- Positionnement quadrant
- Lecture stratégique (priorité d’action, vigilance, etc.)

---

## 🤖 Machine Learning & segmentation (Dataiku + Jupyter)

Le projet inclut une **approche exploratoire de segmentation** :

- **EDA en Python (Jupyter)**
  - analyse des distributions
  - corrélations ESG / finance / secteur
- **Clustering (K-Means)**
  - identification de profils d’entreprises
  - segmentation par maturité ESG et risque

👉 Le ML est utilisé **comme outil d’analyse**, pas comme finalité :
- pas de sur-promesse
- priorité à l’interprétabilité

---

## 📤 Export vers Power BI

Les datasets finaux issus de Dataiku sont :

- **stables**
- **dénormalisés**
- **pensés pour l’analyse métier**

Ils sont ensuite utilisés dans Power BI pour :
- tableaux de bord ESG
- lecture sectorielle & géographique
- restitution CSRD orientée décision

👉 Toute la logique métier **reste dans Dataiku**, Power BI est utilisé comme **outil de pilotage**, pas de calcul complexe.

---

## ✅ Ce que démontre ce projet

✔ Capacité à structurer un **projet Dataiku de bout en bout**  
✔ Maîtrise des **enjeux ESG & CSRD**, au-delà de la technique  
✔ Approche **pragmatique, explicable et orientée décision**  
✔ Intégration fluide **Python · Dataiku · Power BI**

---

## 🧩 Technologies utilisées

- **Dataiku DSS** (Flow, Recipes, scoring, préparation)
- **Python / Jupyter** (EDA, clustering, analyses exploratoires)
- **Power BI** (restitution, storytelling, dashboards)
- **K-Means** (segmentation ESG)
- **SQL / logique analytique**

---

## 📌 Positionnement du projet

Ce projet est conçu comme :
> un **exemple réaliste de chaîne ESG industrielle**,  
> applicable à un contexte **CSRD / pilotage stratégique**,  
> et non comme un simple exercice académique.

---

👤 **Auteur**  
Aurélien Prat – Consultant BI & Data  
Power BI · Dataiku · Python · ESG / CSRD