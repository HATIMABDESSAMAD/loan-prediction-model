# Modèle de Prédiction d'Approbation de Prêts

## Description
Ce projet implémente un modèle de régression logistique pour prédire l'approbation des demandes de prêt bancaire. Le modèle utilise plusieurs caractéristiques des demandeurs pour faire des prédictions fiables.

## Caractéristiques du modèle
- **Algorithm**: Régression Logistique (Logistic Regression)
- **Variables prédictives**: 
  - Statut marital (married)
  - Historique de crédit (ch)
  - Revenus (income)
  - Montant du prêt (Loanamt)
- **Variable cible**: Statut d'approbation (status)

## Données
Le dataset `01Exercise1.csv` contient 202 observations avec les colonnes suivantes :
- `gender`: Sexe du demandeur
- `married`: Statut marital (Yes/No)
- `ch`: Historique de crédit (1/0)
- `income`: Revenus annuels
- `Loanamt`: Montant du prêt demandé
- `status`: Statut d'approbation (Y/N)

## Préparation des données
Le modèle effectue les étapes de préparation suivantes :
1. Suppression des valeurs manquantes
2. Suppression de la variable `gender` (considérée comme non pertinente)
3. Création de variables dummy pour les variables catégorielles
4. Normalisation des variables numériques (revenus et montant du prêt)

## Installation
```bash
pip install -r requirements.txt
```

## Utilisation
```python
python loan_prediction_model.py
```

## Structure du projet
```
├── README.md
├── requirements.txt
├── loan_prediction_model.py    # Script principal
└── 01Exercise1.csv            # Dataset
```

## Résultats
Le modèle divise les données en 70% pour l'entraînement et 30% pour les tests, et génère :
- Matrice de confusion
- Score de précision du modèle

## Auteur
Développé pour l'analyse prédictive d'approbation de prêts bancaires.