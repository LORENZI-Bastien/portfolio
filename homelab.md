# Homelab : source de vérité

Ce fichier alimente la section « Homelab » du site (`index.html#homelab`) et du profil GitHub.
Une tâche planifiée le relit chaque jour à 5 h et met à jour les deux si quelque chose a changé.

**Règles :** rien de sensible ici (pas d'IP, de nom de domaine, de nom de machine, de compte, d'identifiant ni de nombre d'entrées). Ce fichier n'est pas servi par le site (`_redirects`).

*Dernière mise à jour : 8 décembre 2026*

## En bref
Homelab sobre en énergie : tous les services tournent sur un Raspberry Pi 5 allumé 24 h/24, en conteneurs Docker. Une tour éteinte la plupart du temps sert de stockage et de sauvegarde, réveillée par le Pi via Wake-on-LAN. Accès à distance uniquement par Tailscale, aucun port ouvert sur la box, tous les services en HTTPS.

## Évolution de l'architecture
- **Au départ :** une tour Windows de récupération (Docker sous WSL2, GPU) faisait tourner 14 conteneurs, dont une IA locale.
- **7 novembre 2026 :** le Pi devient le serveur 24 h/24, la tour ne devait plus être réveillée que pour l'IA et les tâches lourdes.
- **9 novembre 2026 :** l'IA locale est abandonnée et tous les services tournent sur le Pi. Les services de la tour sont arrêtés (rien n'a été supprimé), et la tour sera vendue une fois les disques déplacés.
- **30 novembre 2026 :** la tour est finalement gardée comme machine de stockage et de sauvegarde. Plus aucun service homelab dessus (Docker, WSL et l'IA locale désinstallés, environ 76 Go libérés sur le SSD, RAM au repos divisée par deux). Le Pi la rallume à distance par Wake-on-LAN.

## Machines
| Machine | Matériel | Système | Rôle |
|---|---|---|---|
| Raspberry Pi 5 | 8 Go, SSD NVMe 256 Go | Raspberry Pi OS 64 bits, Docker | Serveur unique, allumé 24 h/24 |
| Tour | Ryzen 5 1600, 16 Go, GTX 1660 Super 6 Go, disques 2 To « Stockage », 1 To « Sauvegarde » et 4 To libre | Windows 10 | Stockage et sauvegarde, éteinte par défaut, réveillée par le Pi (Wake-on-LAN) |

## Services (sur le Pi)
- **Vaultwarden** : gestionnaire de mots de passe compatible Bitwarden
- **Radicale** : calendrier partagé (CalDAV)
- **Immich** : photos, sauvegarde automatique des téléphones, reconnaissance de visages sur le processeur
- **AdGuard Home** : DNS filtrant de tout le VPN, résolveurs amont en DoH (Quad9 et Cloudflare)
- **n8n** : automatisations, dont le résumé quotidien des mails
- **Uptime Kuma** : supervision de disponibilité (10 sondes, voir « Supervision »)
- **Home Assistant** : domotique
- **Homepage** : portail d'accueil
- **Point politique quotidien** : projet maison (voir plus bas), envoyé chaque matin sur Discord

## Projets maison : le récap du matin sur Discord
Chaque matin, trois messages automatiques arrivent sur un serveur Discord privé : deux à 7 h 45, un à 8 h.

**Point politique** : petit service en Python (sans dépendance), dans un conteneur Docker sur le Pi, sans aucun port ouvert. Chaque matin, il lit les données ouvertes officielles (scrutins de l'Assemblée nationale, scrutins et textes du Sénat, Panorama des lois de vie-publique) et envoie un résumé neutre sur un salon Discord : votes importants adoptés ou rejetés, détail par groupe politique masqué, et fichier joint avec le vote nominatif des députés et sénateurs. Mise en page pensée pour la lecture sur téléphone : titres courts, chiffres sur une ligne, détail des votes par groupe (pour, contre, abstention) masqué en spoiler, liens cliquables vers les textes. Anti-doublon par fichier d'état, tolérance aux pannes d'une source, 10 tests unitaires. Code source : [outils/point-politique](outils/point-politique/).

**Point actu** : les 10 infos du jour en format court, rédigées par une tâche d'IA planifiée (recherche web et revues de presse) et postées sous forme de cartes (embeds Discord) via webhook.

**Résumé des mails** (depuis le 4 décembre 2026) : à 8 h, n8n sur le Pi lit Gmail en lecture seule (OAuth Google limité au scope `gmail.readonly`, appel direct à l'API par un nœud HTTP Request) et poste l'expéditeur et l'objet des mails non lus des dernières 24 h, sans les onglets Promotions et Réseaux sociaux. Lecture seule par choix : rien ne peut être envoyé ni supprimé depuis l'automatisation.

## Projet lié : site Hypixel Bazaar
Site et fonctions serverless sur Netlify (hors homelab) qui suivent les prix du Bazaar d'Hypixel SkyBlock avec l'API publique officielle, sans aucune clé ni automatisation du jeu. Des fonctions planifiées toutes les 15 minutes envoient sur Discord les alertes de baisse de prix et les rappels d'événements.
- **8 décembre 2026 :** l'onglet Profil (lecture du profil joueur et tableau des accessoires) a été retiré. Hypixel a refusé la clé d'API personnelle, et la clé de développement expire tous les 3 jours, ce qui n'est pas tenable pour un service.
- Les fonctions planifiées sont passées de 5 à 15 minutes pour rester dans le quota gratuit de Netlify, dont les crédits du mois avaient été épuisés début décembre.

## Réseau
- Un seul réseau local derrière la box, pas de VLAN
- Tailscale (WireGuard) relie le Pi, les ordinateurs et les téléphones, à la maison comme en 4G
- MagicDNS, `tailscale serve` comme reverse proxy HTTPS, certificats Let's Encrypt
- AdGuard Home sur le Pi sert de DNS filtrant à tout le VPN, avec un plan de repli si le Pi tombe

## Sécurité
- Aucun service exposé sur Internet, aucune redirection de port
- Ports des conteneurs liés à la machine locale uniquement
- Pare-feu hôte, activé avec un retour arrière automatique
- SSH par clé, mises à jour de sécurité automatiques
- Secrets dans des fichiers à accès restreint, jamais dans le code
- Gestionnaire de mots de passe : inscriptions fermées et double authentification (TOTP) activée, code de récupération gardé hors ligne, testée sur mobile et navigateur
- Expiration de clé désactivée pour le serveur dans Tailscale, pour qu'il ne se déconnecte jamais tout seul du VPN
- Rotation des 4 webhooks Discord (alertes, événements, point politique, point actu) qui avaient été exposés en clair : nouveau webhook créé et posé là où il sert (variable secrète, fichier `.env`, tâche planifiée), ancien supprimé seulement après vérification, sans coupure

## Supervision
Uptime Kuma surveille 10 cibles : le portail Homepage, Home Assistant, Immich, Vaultwarden, Radicale, n8n, l'interface d'AdGuard, la résolution DNS d'AdGuard (une vraie requête DNS, pas seulement la page web), mon site Hypixel Bazaar hébergé sur Netlify et un ping de la tour. Kuma tourne en réseau hôte, n'écoute qu'en local et n'est accessible que par Tailscale.

## Sauvegardes
- Choix : sauvegardes versionnées sur un disque séparé (rsync avec instantanés datés + dumps cohérents des bases) plutôt qu'un RAID, qui recopie aussi les erreurs
- Le premier disque de sauvegarde (4 To) s'est révélé défaillant et a été retiré
- Disques de la tour réorganisés : un disque « Stockage » pour les données et un disque « Sauvegarde » qui en est la copie, vérifiée fichier par fichier
- Export chiffré du coffre de mots de passe gardé hors du serveur
- **En cours : la sauvegarde nocturne automatique des données du Pi**, qui n'est pas encore en place

## Problèmes résolus
- Deux machines invisibles sur le VPN : connectées avec deux comptes différents
- Données « perdues » au redémarrage : Docker démarrait avant WSL, script de démarrage qui attend
- Disque de sauvegarde défaillant : diagnostic par les journaux et `chkdsk` en lecture seule
- Migration de services vers le Pi : export des bases, transfert chiffré, SHA256, comparaison des comptages
- IA dans 6 Go de VRAM (avant l'abandon de l'IA locale) : modèles 4-8 B, un seul chargé à la fois
- Reverse proxy refusé par Home Assistant : déclarer le proxy de confiance
- Wake-on-LAN qui ne réveillait pas la tour éteinte : désactiver l'ErP et autoriser le réveil par PCI-E dans le BIOS, installer le pilote réseau du constructeur (le pilote générique de Windows ne gère pas le réveil), activer le réveil par paquet magique et désactiver le démarrage rapide de Windows
- Uptime Kuma incapable de joindre les services par le VPN : le réseau pont de Docker ne voit pas l'interface Tailscale, passage du conteneur en réseau hôte en gardant l'écoute en local uniquement
- Erreurs 403 intermittentes du résolveur DNS chiffré amont : ajout d'un second résolveur (Cloudflare) à côté de Quad9 dans AdGuard
- Crédits mensuels Netlify épuisés : les fonctions planifiées toutes les 5 minutes consommaient trop, passage à 15 minutes
- Mots de passe d'admin perdus : réinitialisation sans perte de données, après sauvegarde des bases

## Ce que j'ai appris
WSL2, Docker Compose (volumes, bind mounts, profils, limites mémoire), Tailscale et WireGuard, reverse proxy et TLS, DNS filtrant et DoH, pare-feu hôte, SSH par clé, cloud-init, dump et restauration PostgreSQL / SQLite, rsync, diagnostic d'un disque qui lâche (journaux système, ne jamais réparer en écriture un disque mourant), migration vérifiée de services Docker d'une machine Windows/WSL vers un serveur ARM, lecture de vraies données ouvertes (JSON, RSS, HTML, gzip non annoncé), envoi de fichiers en multipart vers Discord. Wake-on-LAN (état S5, option ErP, paquet magique UDP en broadcast), copie miroir avec robocopy (et ses attributs cachés créés depuis une racine de disque), vérification d'intégrité par SHA256, modes réseau de Docker (pont ou hôte) et supervision par sondes HTTP, DNS et ping. OAuth 2.0 avec le plus petit scope possible (principe du moindre privilège). Le plan gratuit de Netlify fonctionne désormais par crédits, et une tâche planifiée trop fréquente suffit à les épuiser. Un webhook est un secret qui donne un droit d'écriture : on le change sans coupure en créant le nouveau avant de supprimer l'ancien. Et surtout : sans IA locale, un serveur basse consommation suffit largement.

## En cours
- Sauvegarde nocturne automatique : le Pi réveille la tour, la tour récupère les données du Pi par SSH avec rclone (en incrémental), les copie sur le disque « Sauvegarde », puis s'éteint

## Prévu
- Après Noël : boîtier 4 baies USB sur le Pi (disque de données de 4 To + disque de 1 To récupéré) pour y remettre Jellyfin et Navidrome
- ACL Tailscale écrites à la main
- Labo Kubernetes (k3s)
