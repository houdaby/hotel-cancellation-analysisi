# Documentation technique

## Environnement
- Python 3
- Bibliothèques : pandas, numpy, matplotlib, seaborn, jupyter (voir `requirements.txt`)

## Étapes du notebook

| Étape | Code principal | Rôle |
|---|---|---|
| Chargement | `pd.read_csv('../data/hotel_bookings.csv')` | Lire le dataset |
| Exploration | `df.shape`, `df.info()`, `df.describe()` | Structure et statistiques |
| Valeurs manquantes | `df.replace('NULL', np.nan)` | Le fichier écrit NULL en texte |
| Colonne `company` | `df.drop(columns=['company'])` | Presque entièrement vide |
| Imputation | `fillna(0)` sur children, `fillna('Inconnu')` sur country | Compléter les valeurs |
| Doublons | `df.drop_duplicates()` | 32 001 lignes supprimées |
| Anomalies | adults + children + babies = 0 | Réservations sans client |
| Variable cible | `df['annule'] = (df['is_canceled'] == 'yes').astype(int)` | 0 ou 1 |
| Taux par hôtel | `df.groupby('hotel')['annule'].mean()` | Question 1 |
| Tranches de lead time | `pd.cut(df['lead_time'], ...)` | Question 2 |
| Analyse mensuelle | `groupby('arrival_date_month')` | Question 3 |
| Segments | `groupby('market_segment')`, `groupby('deposit_type')` | Canaux à risque |

## Variables créées
- `annule` : variable cible (0 = maintenue, 1 = annulée)
- `tranche` : tranche de délai de réservation

## Points d'attention
- Dans ce fichier, `is_canceled` contient yes/no (et non 0/1).
- Exécuter les cellules du notebook dans l'ordre, de haut en bas.

## Limites
- Analyse descriptive : elle montre des corrélations, pas des causes.
- Pas de modèle prédictif pour le moment (perspective : Random Forest).
