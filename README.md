# 📊 Projet d'Analyse de Données — ESSAI

**Racisme Perçu, Ouverture Culturelle et Positionnements Sociaux chez les Étudiants Tunisiens**

Ce projet présente une analyse statistique explorant les attitudes d'une cohorte d'étudiants face à l'altérité et aux discriminations. Écrit entièrement en R via R Markdown, le projet applique un pipeline complet d'analyses multivariées pour extraire les structures latentes des données collectées par questionnaire.

## 🎯 Objectifs
1. **Identifier les structures latentes** des attitudes d'ouverture culturelle et de perception du racisme (ACP).
2. **Explorer les associations** entre variables sociodémographiques et qualitatives, telles que le niveau d'étude, la confiance dans les institutions et le positionnement politique (AFC).
3. **Synthétiser l'ensemble du profil attitudinal** et sociodémographique (ACM).
4. **Dégager des profils typologiques** d'étudiants au moyen de clusters homogènes (CAH).

## 📈 Méthodologie
L'analyse repose sur les techniques de la statistique exploratoire multidimensionnelle :
- **ACP (Analyse en Composantes Principales)** : Réduction de dimensionnalité sur les échelles d'Ouverture Culturelle (12 items) et de Racisme Perçu (12 items).
- **AFC (Analyse Factorielle des Correspondances)** : Étude croisée des positionnements sociaux (ex: perception des institutions × politiques migratoires).
- **ACM (Analyse des Correspondances Multiples)** : Synthèse globale de 9 variables qualitatives simultanées.
- **CAH (Classification Ascendante Hiérarchique)** : Clustering (méthode de Ward) basé sur les scores factoriels pour construire une typologie des répondants.

## 🛠️ Technologies et Packages R
- **Langage** : R
- **Documents** : R Markdown (`rmarkdown`, `knitr`, `kableExtra`)
- **Manipulation & Visualisation base** : `tidyverse` (`dplyr`, `ggplot2`), `gridExtra`, `ggrepel`
- **Analyses Factorielles & Clustering** : `FactoMineR`, `factoextra`, `dendextend`
- **Corrélations & Fiabilité** : `corrplot`, `psych`

## 🚀 Exécution locale
Pour reproduire l'analyse ou re-compiler le rapport :

1. Clonez ou téléchargez ce dépôt.
2. Assurez-vous d'avoir R et RStudio installés.
3. Installez les paquets requis depuis la console R :
   ```r
   install.packages(c("tidyverse", "FactoMineR", "factoextra", "corrplot", "psych", 
                      "knitr", "kableExtra", "gridExtra", "ggrepel", "scales", 
                      "dendextend", "latex2exp"))
   ```
4. Ouvrez `Projet_Analyse_Donnees_enrichi.Rmd`.
5. Cliquez sur **Knit** (Knit to HTML ou Knit to PDF).
   > *Note : Pour tricoter en format PDF, un compilateur LaTeX (comme `tinytex` ou MiKTeX) est nécessaire sur votre système.*

## 📁 Structure des Fichiers
- `acp.csv` : Jeu de données brut (réponses au questionnaire, anonymisées).
- `Projet_Analyse_Donnees_enrichi.Rmd` : Le notebook source avec tout le code R et l'interprétation.
- `Projet_Analyse_Donnees_enrichi.pdf` / `.html` : Les rapports finaux compilés.
