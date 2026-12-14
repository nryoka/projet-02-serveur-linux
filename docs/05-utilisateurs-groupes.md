# Gestion des utilisateurs et des groupes
## 1. Objectif

L'objectif est de créer des comptes utilisateurs Linux et d'organiser les accès à l'aide de groupes.

L'organisation étudiée comprend trois services :

- Direction
- Comptabilité
- Informatique

## 2. Création des groupes

Commandes utilisées :

```bash
groupadd direction
groupadd comptabilite
groupadd informatique
```

Chaque groupe représente un service de l'entreprise.

## 3. Création des utilisateurs

Commandes utilisées :

```bash
useradd -m -g direction dir01
useradd -m -g comptabilite compta01
useradd -m -g informatique info01
```

- `-m` : crée le répertoire personnel de l'utilisateur.
- `-g` : définit son groupe principal.

Les mots de passe ont ensuite été définis avec la commande `passwd`.

## 4. Organisation des comptes

| Service | Utilisateur | Groupe principal |
|---|---|---|
| Direction | `dir01` | `direction` |
| Comptabilité | `compta01` | `comptabilite` |
| Informatique | `info01` | `informatique` |

## 5. Vérifications

Plusieurs commandes ont été utilisées :

```bash
getent group direction comptabilite informatique
getent passwd dir01 compta01 info01

id dir01
id compta01
id info01

groups dir01
groups compta01
groups info01
```

Résultat : les trois comptes existent et appartiennent aux groupes prévus.
[Voir la capture des vérifications](../screenshots/verification-utilisateurs-groupes.png)

Les connexions avec chaque compte ont également été testées.

## 6. Répertoires personnels et permissions

Chaque utilisateur possède un répertoire personnel :

| Utilisateur | Répertoire |
|---|---|
| `dir01` | `/home/dir01` |
| `compta01` | `/home/compta01` |
| `info01` | `/home/info01` |

Vérification :

```bash
ls -ld /home/dir01 /home/compta01 /home/info01
```

Les trois répertoires appartiennent à leurs utilisateurs respectifs et affichent les permissions `drwx------` (700).
[Voir la capture des permissions](../screenshots/permissions-repertoires-personnels.png)
Cela signifie que seul le propriétaire dispose des droits de lecture, d'écriture et de traversée du répertoire.

## 7. Résultat obtenu

Les trois comptes locaux sont opérationnels. Chaque utilisateur possède son groupe principal et son répertoire personnel privé.

Cette organisation constitue la base de la gestion des accès aux futurs dossiers partagés avec Samba.
