# Diagnostic du serveur Debian

## 1. Informations système

| Élément | Valeur |
|---|---|
| OS | Debian 13.7 (Trixie) |
| Hostname | `SRV-FILES` |
| Noyau | `6.12.21+deb13-amd64` |
| Architecture | x86-64 |
| Virtualisation | Oracle VirtualBox |

Commande : `hostnamectl`

## 2. Vérification des ressources

Commandes exécutées :

```bash
lscpu
free -h
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

## 3. Configuration réseau

Interface réseau : `enp0s3`

Commandes exécutées :

```bash
ip -br addr
ip addr show enp0s3
ip route
```

## 4. Tests de connectivité

| Test | Résultat |
|---|---|
| Ping de la passerelle | Réussi |
| Ping de `1.1.1.1` | Réussi |
| Résolution de `debian.org` | Échec initial |

## 5. Incident DNS

**Constat :** les DNS reçus automatiquement par DHCP ne permettaient pas de résoudre les noms de domaine.

DNS initialement configurés :
- `192.70.82.4`
- `192.70.82.5`
- `fd17:625c:f037:2::3`

**Action :** configuration temporaire du DNS public Cloudflare (`1.1.1.1`) dans `/etc/resolv.conf`.

**Vérification :** résolution de `debian.org` avec `getent hosts`.

**État :** configuration temporaire, à rendre persistante.

## 6. Mise à jour du système

Commandes exécutées :

```bash
apt update
apt upgrade
```

Résultat : liste des paquets actualisée, aucune mise à niveau nécessaire.
