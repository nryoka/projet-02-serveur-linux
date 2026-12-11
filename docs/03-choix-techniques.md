## 1. Objectif de conception
L'Objectif est de centraliser le stockage des fichiers, de contrôler les accès des utilisateurs et de faciliter l'administration et la surveillance du serveur. 

## 2. Architecture retenue
L'infrastructure repose sur un serveur Debian virtualisé, administré à distance depuis un poste Windows.
Les services prévus sont: 
- **Samba :** centralisation et partage des fichiers entre les services de l'entreprise.
- **SSH :** administration distante du serveur.
- **OpenLDAP :** centralisation de la gestion des comptes utilisateurs
- **Zabbix :** surveillance de l'état et des ressources du serveur.

## 3. Décisions techniques

| Décision technique | Justification |
|---|---|
| Debian sans interface graphique | Réduire les ressources utilisées par le serveur et privilégier l'administration en ligne de commande. |
| VirtualBox | Déployer et tester l'infrastructure sans matériel physique dédié. |
| SSH | Administrer le serveur à distance depuis un poste Windows. |
| Samba | Permettre aux postes Windows d'accéder aux fichiers partagés sur le serveur Linux. |
| OpenLDAP | Centraliser la gestion des comptes utilisateurs et éviter leur gestion individuelle sur chaque service. |
| Zabbix | Surveiller l'état du serveur, ses ressources et détecter les problèmes de fonctionnement. |

## 4. Évolution de l'infrastructure
Le déploiement sera progressif : mise en place du système de base, gestion des utilisateurs et des droits d'accès, partage des fichiers, puis centralisation des comptes et supervision.

Les choix pourront évoluer selon les besoins et les résultats des tests.
