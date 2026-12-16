# Préparation des dossiers partagés

## 1. Objectif

Créer une arborescence de dossiers destinée aux trois services :

- Direction
- Comptabilité
- Informatique

L'accès aux dossiers est géré par groupes Linux afin d'éviter l'attribution de droits individuels.

## 2. Création de l'arborescence

Le répertoire principal est `/srv/partages`.

```text
/srv/partages/
├── direction/
├── comptabilite/
└── informatique/
```

Commandes utilisées :

```bash
mkdir -p /srv/partages
mkdir /srv/partages/direction
mkdir /srv/partages/comptabilite
mkdir /srv/partages/informatique
```

**Capture de l'arborescence et des permissions :**

[Voir la capture de l'arborescence et des permissions](../screenshots/arborescence-et-permissions-partages.png)

## 3. Attribution des groupes

Le compte `root` reste propriétaire des dossiers. Chaque dossier est associé au groupe de son service.

Commandes utilisées :

```bash
chown :direction /srv/partages/direction
chown :comptabilite /srv/partages/comptabilite
chown :informatique /srv/partages/informatique
```

## 4. Configuration des permissions

Les permissions `2770` ont été appliquées aux trois dossiers :

```bash
chmod 2770 /srv/partages/direction
chmod 2770 /srv/partages/comptabilite
chmod 2770 /srv/partages/informatique
```

Cette configuration permet :

- À `root` de conserver tous les droits.
- Aux membres du groupe associé de lire, modifier et parcourir le dossier.
- Aux autres utilisateurs de n'avoir aucun accès.
- Au bit SGID de faire hériter aux nouveaux éléments du groupe propriétaire du dossier parent.

## 5. Vérification des accès

Un fichier de test `test.txt` a été créé par `dir01` dans le dossier Direction.

Le groupe `direction` a été automatiquement attribué au fichier grâce au bit SGID.

Les permissions du fichier ont ensuite été réglées sur `660` :

```bash
chmod 660 test.txt
```

Cela autorise la lecture et l'écriture au propriétaire et au groupe, sans accès pour les autres utilisateurs.

**Test d'accès au dossier Direction :**

[Voir la capture du test d'accès](../screenshots/test-acces-direction.png)

Un test avec `compta01` a également confirmé que ce compte ne pouvait pas accéder au dossier Direction.

**Test de refus d'accès :**

[Voir la capture du refus d'accès](../screenshots/test-refus-acces.png)

## 6. Résultat obtenu

L'arborescence des trois services est créée. Les dossiers sont associés à leurs groupes respectifs et les permissions permettent de séparer les accès.

Les tests confirment qu'un utilisateur peut accéder au dossier de son service, mais pas à celui d'un autre service.

Cette préparation constitue la base de la configuration des partages réseau avec Samba.
