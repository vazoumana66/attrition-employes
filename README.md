# Attrition des employés

Prédiction du départ d'un employé et analyse des facteurs de risque, sur 1 001 employés.

📄 [Rapport](rapport.pdf) · 📓 [Notebook](attrition_employes.ipynb)

## Résultats

| Modèle | AUC en test | AUC en validation croisée |
|---|---|---|
| **Régression logistique** | 0,891 | **0,861** |
| Analyse discriminante linéaire | **0,892** | 0,855 |
| Analyse discriminante quadratique | 0,823 | 0,820 |

Les heures de travail et la distance au domicile augmentent le risque de départ. L'ancienneté, la satisfaction et le salaire le réduisent.

<img src="figures/odds_ratios.png" width="75%" alt="Odds ratios de la régression logistique">

*Odds ratios pour une hausse d'un écart-type. Au-dessus de 1, le risque de départ augmente ; en dessous, il diminue. En gris, les effets les plus faibles.*

## Démarche

1. Nettoyage des données brutes
2. Exploration des facteurs de départ
3. Régression logistique, analyses discriminantes linéaire et quadratique
4. Traitement du déséquilibre des classes
5. Interprétation et recommandations

## Recommandations

- Surveiller la charge au-delà de 47 heures par semaine
- Accompagner les trois premières années
- Mesurer régulièrement la satisfaction
- Tenir compte du trajet au-delà de 11 kilomètres

## Utilisation

Python 3.12. Le fichier de données se place dans [`data/`](data/).

```bash
pip install -r requirements.txt
jupyter notebook attrition_employes.ipynb
```

## Outils

Python · pandas · scikit-learn · statsmodels · matplotlib

## Auteur

KANTE Vazoumana  
Master 1 Data Science & IA, Université Félix Houphouët-Boigny

Données : fichier fourni dans le cadre du cours, non redistribué
