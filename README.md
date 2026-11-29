# Camargue Découverte — Réservations & Planning

Application de réservation et de planning pour une flotte de **5 péniches** au départ du **port d'Aigues-Mortes** (Quai du Roi Saint-Louis), pour la découverte de la Petite Camargue.

## Formules de croisière

| # | Formule | Durée | Prix indicatif |
|---|---------|-------|----------------|
| 1 | Promenade | 1h30 | 16 € |
| 2 | Promenade avec arrêt manade | 2h30 | 26 € |
| 3 | Croisière repas | 3h | 55 € |
| 4 | Croisière & repas aux mas, manade dégustation | 4h30 | 75 € |
| 5 | Promenade Petite Camargue (navette) Grau du Roi | 1h | 10 € |

Durées et prix modifiables dans l'onglet **Flotte & Formules**.

## Fonctionnalités

- **Planning hebdomadaire** : vue semaine, une ligne par péniche, réservations colorées par formule, navigation semaine par semaine.
- **Réservations** : création/modification/suppression avec client, téléphone, passagers, prix, notes, statut (Confirmée / Option / Annulée).
- **Détection de conflits** : alerte en cas de chevauchement sur une même péniche et si le nombre de passagers dépasse la capacité.
- **Statistiques** : réservations, passagers, chiffre d'affaires, répartition par formule.
- **Export CSV** de la liste des réservations (compatible Excel).
- **Configuration** : noms et capacités des péniches, intitulés, durées et prix des formules.

## Utilisation

Ouvrir `index.html` dans un navigateur (aucun serveur requis). Les données sont enregistrées localement dans le navigateur (localStorage).

- `← / →` : changer de semaine
- Clic sur une réservation du planning : la modifier
- Onglet Réservations : filtres par date, péniche, statut, client

## Fiche technique

HTML + CSS + JavaScript vanilla, sans dépendance, fichier unique (~27 Ko).
