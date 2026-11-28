# Analyse des annulations de réservations hôtelières

Mini-projet d'analyse de données et de visualisation en Python.
**Groupe 10, Tourisme et Hôtellerie**

EST Oujda, Département Informatique, Filière IDIA (Section A Gr 1), Année 2025-2026
Encadrant : M. Taha-Amine Miri
Réalisé par : Bakraoui Khaoula et Bouyanchouch Houda

## Contexte et problématique

Dans l'hôtellerie, une chambre réservée puis annulée à la dernière minute est un produit périssable perdu. Ce projet étudie les annulations d'un groupe hôtelier pour comprendre qui annule, quand et pourquoi.

**Problématique :** dans quelle mesure l'analyse exploratoire des données de réservation permet-elle d'isoler les facteurs de risque d'annulation pour protéger la rentabilité du groupe ?

## Questions étudiées

1. Quel est le taux d'annulation global, et quelle différence entre City Hotel et Resort Hotel ?
2. Existe-t-il un lien entre le délai de réservation (lead time) et l'annulation ?
3. Quels mois concentrent le plus de réservations et d'annulations ?
4. Quelles recommandations proposer à la direction ?

## Données

Dataset Kaggle **Hotel Booking Demand** (fichier `hotel_bookings.csv`), qui contient des réservations de deux hôtels (City Hotel et Resort Hotel).

## Méthodologie

Outils : Python, Pandas, NumPy, Matplotlib, Seaborn.

**1. Nettoyage des données**
- Suppression de la colonne `company` (presque entièrement vide)
- `children` manquant remplacé par 0, `country` manquant remplacé par « Inconnu »
- Suppression de 32 001 doublons
- Suppression des réservations sans aucun client (0 adulte, 0 enfant, 0 bébé)
- Résultat : **87 223 réservations** analysées

**2. Exploration** : analyse bivariée, tableaux croisés, tranches de lead time, analyse par mois.

**3. Recommandations** : plan d'action métier.

## Résultats principaux

| Indicateur | Résultat |
|---|---|
| Taux d'annulation global | 27,53 % |
| City Hotel | 30,04 % |
| Resort Hotel | 23,58 % |
| Lead time de 0 à 7 jours | 8,15 % |
| Lead time de plus de 365 jours | 41,18 % |
| Mois le plus chargé | Août (taux de 32,22 %) |
| Mois le plus stable | Novembre (20,95 %) |
| Agences en ligne | 35,10 % |
| Canal direct | 15,34 % |

L'annulation n'est pas aléatoire : elle augmente avec le délai de réservation, elle est plus forte en City Hotel et elle est concentrée sur les agences en ligne.

## Recommandations

1. Imposer un acompte non remboursable de 20 % pour les réservations faites plus de 90 jours à l'avance, et proposer un tarif flexible et un tarif ferme moins cher.
2. Développer les ventes directes (petit-déjeuner ou Wi-Fi premium offert).
3. Envoyer des rappels automatiques à J-30 et J-14.

**Perspective :** déployer un modèle de Machine Learning (Random Forest) pour donner un score de risque d'annulation à chaque réservation.

## Contenu du dépôt

- `analyse_annulations.ipynb` : notebook d'analyse
- `Presentation_Groupe10_Hotel (1).pptx` : présentation
- `docs/` : documentation fonctionnelle et technique
- `requirements.txt` : bibliothèques nécessaires

Le jeu de données `hotel_bookings.csv` est disponible sur Kaggle (Hotel Booking Demand).
## Exécution

```bash
pip install -r requirements.txt
jupyter notebook
```

## Documentation

- [Documentation fonctionnelle](docs/documentation_fonctionnelle.md)
- [Documentation technique](docs/documentation_technique.md)
