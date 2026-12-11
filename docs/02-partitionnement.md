## 1. Objectif

Le partitionnement a été réalisé afin de séparer le système d'exploitation des données destinées aux services de l'entreprise.

Cette organisation facilite l'administration du serveur et limite les risques qu'une augmentation des données partagées affecte l'espace disponible pour le système.

## 2. Configuration du disque

Le serveur dispose d'un disque virtuel de 32,2 Go créé avec VirtualBox.

Le partitionnement réalisé est le suivant :
![Voir la capture du partitionnement](../screenshots/partitionnement.png)

## 3. Justification des choix

- **Séparation de `/` et de `/srv` :** isoler les données des services du système afin de limiter les risques liés à leur croissance.

- **15 Go pour `/` :** réserver l'espace nécessaire au système Debian et aux logiciels.

- **12 Go pour `/srv` :** privilégier le stockage des données, au cœur de ce projet.

- **4,7 Go de swap :** disposer d'un espace d'échange supplémentaire lorsque la mémoire RAM est insuffisante.

- **UEFI :** utiliser le mode de démarrage retenu pour cette machine virtuelle, avec une partition EFI dédiée.

