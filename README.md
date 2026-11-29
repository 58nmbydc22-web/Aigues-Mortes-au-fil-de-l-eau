# Croisière de Camargue — Réservations & Planning

Application de réservation et de planning pour la flotte de **Croisière de Camargue** (SARL Isles de Stel) au départ du **port d'Aigues-Mortes**, face à la Tour de Constance (Quai de Commerce, 30220 Aigues-Mortes).

## Flotte (5 bateaux)

| Bateau | Capacité |
|--------|----------|
| Péniche Isles de Stel I | 140 passagers |
| Péniche Isles de Stel II | 120 passagers |
| Bateau Constance | 90 passagers |
| Bateau Iris | 60 passagers |
| Navette Petite Camargue (Grau du Roi) | 50 passagers |

## Formules de croisière

| # | Formule | Horaire | Tarif adulte |
|---|---------|---------|--------------|
| 1 | Promenade 1h30 | — | 16 € |
| 2 | Promenade 2h30, arrêt manade | — | 20 € |
| 3 | Croisière repas au fil de l'eau | 10h30 – 14h30 | 47 € |
| 4 | Croisière & repas aux mas, manade dégustation | 10h30 – 16h00 | 49 € |
| 5 | Navette Petite Camargue, Grau du Roi | — | 10 € |

Durées, intitulés et prix modifiables dans l'onglet **Flotte & Formules**. Embarquement 20 min avant le départ. Contact : 04 66 53 60 70 · contact@croisiere-de-camargue.com

## Fonctionnalités

- **Planning hebdomadaire** : vue semaine, une ligne par bateau, réservations colorées par formule, navigation semaine par semaine.
- **Réservations** : création/modification/suppression avec client, téléphone, passagers, prix, notes, statut (Confirmée / Option / Annulée).
- **Détection de conflits** : alerte en cas de chevauchement sur un même bateau et si le nombre de passagers dépasse la capacité.
- **Statistiques** : réservations, passagers, chiffre d'affaires, répartition par formule.
- **Export CSV** de la liste des réservations (compatible Excel).
- **Configuration** : noms et capacités des bateaux, intitulés, durées et prix des formules.

## Utilisation

Ouvrir `index.html` dans un navigateur (aucun serveur requis). Les données sont enregistrées localement dans le navigateur (localStorage).

- `← / →` : changer de semaine
- Clic sur une réservation du planning : la modifier
- Onglet Réservations : filtres par date, bateau, statut, client

## Fiche technique

HTML + CSS + JavaScript vanilla, sans dépendance, fichier unique. Site de l'activité : [croisiere-de-camargue.com](https://www.croisiere-de-camargue.com/)
