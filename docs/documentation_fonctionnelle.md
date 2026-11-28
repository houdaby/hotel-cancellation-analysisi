# Documentation fonctionnelle

## Objectif métier
Aider la direction d'un groupe hôtelier à réduire les pertes liées aux annulations en identifiant les profils de réservation à risque.

## Utilisateurs visés
- Direction et Revenue Management : lire les résultats et appliquer les recommandations.
- Équipes commerciales : adapter les conditions tarifaires et les canaux de vente.

## Fonctionnalités de l'analyse

| N° | Fonctionnalité | Résultat attendu |
|---|---|---|
| F1 | Taux d'annulation global et par type d'hôtel | Taux en % et graphique en barres |
| F2 | Analyse par délai de réservation (lead time) | Taux par tranche et courbe |
| F3 | Analyse saisonnière | Réservations, annulations et taux par mois |
| F4 | Analyse par canal, segment et type de dépôt | Classement des segments les plus volatils |
| F5 | Recommandations | Plan d'action métier |

## Données d'entrée
Fichier CSV de réservations (une ligne par réservation).

## Règles de gestion
- Une réservation sans client (adultes + enfants + bébés = 0) est une anomalie et elle est supprimée.
- Les doublons stricts sont supprimés pour ne pas compter deux fois la même réservation.
- Un pays manquant est regroupé dans la catégorie « Inconnu ».

## Livrables
Notebook d'analyse, rapport PDF et présentation PowerPoint.
