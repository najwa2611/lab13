# Lab13 

## Description

Application Android de géolocalisation utilisant OpenStreetMap pour afficher et suivre des positions géographiques avec stockage des données sur un serveur PHP/MySQL.

## Prérequis

- Android Studio (version récente)
- JDK 8 ou supérieur
- XAMPP / WAMP / MAMP pour le serveur local
- Appareil Android (API 24+) ou émulateur avec Google Play Services

## Installation

### 1. Base de données

1. Démarrer XAMPP (Apache et MySQL)
2. Ouvrir phpMyAdmin
3. Exécuter le script SQL ci-dessous :

```sql
CREATE DATABASE map_project;

USE map_project;

CREATE TABLE `positions` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `latitude` double NOT NULL,
  `longitude` double NOT NULL,
  `date` datetime NOT NULL,
  `imei` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### 2. Backend PHP

1. Copier les fichiers `createPosition.php` et `getPosition.php` dans :
   - XAMPP: `C:\xampp\htdocs\map_project\`
   - WAMP: `C:\wamp\www\map_project\`

2. Vérifier les identifiants de connexion MySQL dans les fichiers PHP :
   - `$username = "root"`
   - `$password = "votre_password"`

### 3. Projet Android

1. Cloner ou importer le projet dans Android Studio
2. Synchroniser les dépendances Gradle
3. Connecter un appareil ou démarrer un émulateur
4. Exécuter l'application (Run > Run 'app')

## Configuration réseau

L'URL du serveur dans les fichiers Java est configurée pour l'émulateur :
- `10.0.2.2` = localhost de la machine hôte (ou vous pouver metre l add ip de votre pc que vous avez recuperer d apres cmd ipconfig)
Exemple : `http://192.168.1.100/map_project/`

## Fonctionnalités

- Suivi GPS en temps réel (mise à jour toutes les 1min / 150m)
- Envoi automatique des coordonnées au serveur
- Affichage des positions enregistrées sur une carte OpenStreetMap
- Marqueurs personnalisés avec icône redimensionnée
- Zoom et gestes multi-touch sur la carte

## Permissions requises

- `ACCESS_FINE_LOCATION` : Localisation GPS précise
- `ACCESS_COARSE_LOCATION` : Localisation approximative réseau
- `INTERNET` : Communication avec le serveur

## Dépendances principales

- Volley : Requêtes HTTP
- OSMDroid : Cartes OpenStreetMap
- AndroidX : Composants Android modernes
