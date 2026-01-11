Focus Dataiku – Pipeline ESG & Double matérialité (CSRD)
Objectif de cette page

Cette page présente le rôle central de Dataiku DSS dans le projet ESG / CSRD.
L’objectif est de montrer comment Dataiku est utilisé comme plateforme de structuration, d’analyse et de scoring, en amont de la restitution Power BI.

Ce projet ne se limite pas à un exercice technique : il vise à reproduire une chaîne analytique ESG réaliste, exploitable dans un contexte de pilotage stratégique et de conformité CSRD.

Rôle de Dataiku dans le projet

Dataiku est utilisé comme socle analytique principal, avec quatre fonctions clés :

• Préparer et fiabiliser les données ESG
• Construire les scores ESG (E, S, G et Global)
• Mettre en œuvre la logique de double matérialité
• Produire des datasets prêts à l’analyse décisionnelle

L’ensemble des calculs métier est volontairement réalisé en amont, afin de garantir la traçabilité et l’auditabilité des résultats.

Structuration du pipeline Dataiku

Le pipeline Dataiku est organisé autour d’un Flow clair et progressif :

Sources de données
– Données ESG environnementales, sociales et de gouvernance
– Données financières (revenus, intensité carbone, risques)
– Dimensions métier (secteurs, pays, entreprises)

Étapes Dataiku
– Nettoyage et normalisation des indicateurs
– Agrégations par entreprise
– Calcul des scores ESG
– Construction des indicateurs de matérialité
– Segmentation et enrichissements analytiques

Sorties
– Dataset ESG agrégé (1 ligne = 1 entreprise)
– Dataset Double matérialité (performance vs risque financier)
– Datasets optimisés pour Power BI

Préparation et qualité des données

Les recettes Dataiku permettent de garantir :

• Cohérence des formats et des unités
• Gestion contrôlée des valeurs manquantes
• Normalisation des scores (échelles comparables)
• Suppression des ambiguïtés de calcul

Cette étape est essentielle pour éviter toute logique de “boîte noire” dans les analyses ESG.

Calcul des scores ESG

Les scores ESG sont calculés directement dans Dataiku :

– Score Environnement (E)
– Score Social (S)
– Score Gouvernance (G)
– Score ESG Global

Chaque score repose sur :
• des indicateurs explicites
• des pondérations maîtrisées
• une logique reproductible et documentée

Ce choix permet de dissocier clairement :
→ la logique de calcul (Dataiku)
→ la logique de visualisation (Power BI)

Double matérialité : logique mise en œuvre

La double matérialité est construite autour de deux axes distincts :

Matérialité d’impact
– Mesurée via le score ESG Global
– Représente la maturité ESG intrinsèque de l’entreprise

Matérialité financière
– Mesurée via un Financial Risk Score
– Représente l’exposition économique aux risques ESG

Ces deux dimensions sont croisées dans Dataiku afin de :
• positionner chaque entreprise dans un quadrant
• produire une lecture stratégique exploitable
• identifier les priorités d’action ESG

Approche analytique et Machine Learning

Le projet intègre une phase exploratoire avancée :

– EDA en Python (Jupyter)
• distributions des scores
• corrélations ESG / finance / secteurs

– Segmentation par K-Means
• identification de profils d’entreprises
• regroupement par maturité ESG et risque

Le Machine Learning est utilisé comme outil d’analyse, et non comme une finalité :
l’accent est mis sur l’interprétabilité et la valeur métier.

Intégration avec Power BI

Les datasets produits par Dataiku sont :

• stables
• dénormalisés
• orientés analyse métier

Ils sont ensuite consommés dans Power BI pour :
– tableaux de bord ESG
– lecture sectorielle et géographique
– restitution CSRD orientée décision

Toute la logique de calcul reste volontairement hors Power BI.

Ce que démontre ce projet

• Maîtrise de Dataiku dans un contexte ESG / CSRD
• Capacité à structurer un pipeline analytique de bout en bout
• Approche pragmatique, explicable et orientée décision
• Intégration fluide Python – Dataiku – Power BI

Positionnement du projet

Ce projet est conçu comme un cas d’usage réaliste, proche d’un contexte entreprise,
et non comme un simple exercice académique.

Il vise à illustrer une approche industrielle de la donnée ESG, applicable à des enjeux de conformité, de pilotage et de stratégie.
