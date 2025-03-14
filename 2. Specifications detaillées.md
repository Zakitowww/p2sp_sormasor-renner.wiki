# SwissDataRail : specifications

## Introduction

Le but de ce projet est de fournir une analyse du trafic ferroviaire suisse sous différents points de vue. L'application permet à l'utilisateur de visualiser différentes informations sur un train / trajet.

## Données

L'application utilise les données mises à disposition par le site [opentrasportdata.swiss](https://data.opentrasportdata.swiss).

Données/sources utilisées: 
- GTFS-RT (General Transit Feed Specification - Real Time) : données en temps réel concernant retards, suppressions, changement (API)
- GTFS-RT : Service Alerts : information sur les événements impactant un arrêt, un intinéraire ou le réseau (API)
- Train Formation Service : infromations sur la composition des trains (API)
- Occupancy Forecast JSON dataset : prevision sur l'occupation des trains pour 3 mois (ZIP)
- Données réelles : trajets effetivement effectués, disponibles à partir de 2018 (ZIP)

## Fonctionnalités

Affichage d'une carte de la suisse montrant tous les trajets.

### Temps réel

En cliquant sur une ligne, il est possible de voir les trains qui sont en train de circuler ainsi que leur retard et leur occupation estimée / prévue.

Montrer sur la cartes les points chauds (heatmap) des retards, occupation, événements, ...

### Données réelles

Statistique et évaluation de la ponctualité, régularité ou ponctualité d'un train.

Correlations entre les différentes features prises en considération

## Priorisation des taches

1) Exploration superficielle et choix des jeux des données à prendre en considération
2) Collecte des datasets
3) Analyse exploratoire des données choisies
4) Prétraitement, nettoyage, aggregation

Reste à preciser la structure de l'application et les taches nécessaires pour la faire

## Liens

### GTFS
https://opentransportdata.swiss/fr/cookbook/gtfs/

### GTFS-RT
https://opentransportdata.swiss/fr/cookbook/gtfs-rt/
https://data.opentransportdata.swiss/fr/dataset/gtfsrt

### GTFS-RT : Service Alerts
https://opentransportdata.swiss/fr/cookbook/gtfs-sa/
https://data.opentransportdata.swiss/it/dataset/gtfs-sa

### Train Formation Service
https://opentransportdata.swiss/fr/cookbook/formationsdaten/
https://data.opentransportdata.swiss/fr/dataset/formations

### Occupancy Forecast
https://data.opentransportdata.swiss/it/dataset/occupancy-forecast-json-dataset
https://opentransportdata.swiss/fr/cookbook/belegungsprognose/

### Données réelles
https://opentransportdata.swiss/fr/cookbook/actual-data/
https://archive.opentransportdata.swiss/actual_data_archive.htm
https://data.opentransportdata.swiss/fr/dataset/istdaten