# Torrent-Downloader
🌊 Torrent Downloader — Oxtorrent → QBittorrent → NAS → Plex
🎯 Description

Ce projet est un outil en ligne de commande permettant de chercher, sélectionner et télécharger automatiquement des torrents depuis Oxtorrent, puis de les envoyer directement vers QBittorrent via son API.
Les fichiers sont ensuite organisés automatiquement dans un NAS (Films / Séries), avec une intégration transparente dans Plex Media Server.

L’objectif : automatiser tout le pipeline de téléchargement → classement → indexation Plex, sans intervention manuelle.
⭐ Fonctionnalités principales

    🔍 Recherche automatique de torrents sur Oxtorrent

    🧩 Parsing HTML pour extraire les noms, tailles et liens

    🧲 Récupération automatique du magnet link

    🐳 Envoi direct vers QBittorrent via API

    🗂️ Organisation automatique dans /Films ou /Series

    📁 Création automatique de dossiers pour les séries

    📡 Communication avec un NAS (SMB)

    🎬 Compatibilité Plex (indexation automatique)

    🎨 Interface CLI avec couleurs (Colorama)

    ⏳ Effet “slow print” pour une meilleure UX

🛠️ Stack technique

    Python — logique principale

    Requests — scraping HTML

    BeautifulSoup4 — parsing des pages Oxtorrent

    qbittorrent-api / qbittorrent.Client — interaction avec QBittorrent

    Colorama — interface CLI colorée

    OS / Pathlib — gestion des fichiers et dossiers

    SMB / NAS — stockage réseau

    Plex Media Server — indexation automatique

🧩 Architecture du projet

    scraper/ — récupération des résultats Oxtorrent

    parser/ — extraction des liens, tailles, titres

    client/ — connexion à QBittorrent

    nas/ — organisation Films / Séries

    cli/ — interface utilisateur

    utils/ — slowprint, nettoyage HTML, couleurs

🚀 Points techniques intéressants

    Contournement des protections basiques d’Oxtorrent via headers custom

    Extraction des liens via parsing HTML manuel (split, tags, nettoyage)

    Gestion des tailles (MB/GB) avec nettoyage automatique

    Interaction directe avec l’API QBittorrent

    Détection automatique des dossiers de séries sur le NAS

    Création dynamique de nouveaux dossiers si nécessaire

    UX CLI améliorée (couleurs, bannière ASCII, slowprint)

📸 Captures d’écran / Démo

(À ajouter : CLI, recherche, envoi QBittorrent)
📦 Installation

    Installer les dépendances Python

    Configurer l’adresse IP de QBittorrent

    Configurer les chemins NAS

    Lancer le script

    Rechercher un torrent et laisser l’automatisation faire le reste