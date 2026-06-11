# Projet 5 — Créer un domaine Windows Active Directory pour centraliser la gestion des actifs et utilisateurs

> Projet réalisé dans le cadre de la formation **Technicien Informatique** (OpenClassrooms — RNCP niveau 5), novembre 2025.

## Contexte

Mise en place de l'infrastructure d'un **cabinet juridique** (30 utilisateurs, postes Windows 11 Entreprise) : déploiement d'un **domaine Active Directory** pour centraliser l'authentification, les permissions de fichiers et les politiques de poste — et **intégration d'un serveur Nextcloud sous Ubuntu Server au domaine via LDAP** pour le partage de fichiers collaboratif.

## Objectifs techniques

1. Installer et configurer un **contrôleur de domaine Windows Server 2022** (AD DS + DNS + DHCP)
2. Structurer l'AD selon les **bonnes pratiques d'organisation** (OU par service)
3. Appliquer le **modèle AGDLP** (Microsoft) pour la gestion des permissions de fichiers
4. Mettre en place des **GPO** ciblées (mappage de lecteurs réseau, blocage de périphériques amovibles)
5. Installer un **serveur Ubuntu** et le **joindre au domaine AD via Kerberos/SSSD/Realm**
6. Déployer **Nextcloud** et l'intégrer à l'AD via **LDAP** (authentification SSO)

## Architecture

```
                  ┌────────────────────────────┐
                  │      JURISENS.LEX          │
                  │      (domaine AD)          │
                  └────────────┬───────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────┴────────┐    ┌────────┴────────┐    ┌────────┴────────┐
│ SRV-LYO-DC-01  │    │ SRV-LYO-NXCD-01 │    │  PCP-LYO-AST-01 │
│ Windows 2022   │    │ Ubuntu 24 LTS   │    │  Windows 11 Pro │
│ 192.168.10.10  │    │ 192.168.10.20   │    │  192.168.10.51  │
├────────────────┤    ├─────────────────┤    ├─────────────────┤
│ • AD DS        │    │ • OpenSSH       │    │ • Joint au      │
│ • DNS          │    │ • Nextcloud     │    │   domaine       │
│ • DHCP         │    │   (Snap, HTTPS) │    │ • GPO appliquées│
│ • Partages SMB │    │ • Joint au AD   │    │ • Lecteurs S:/U:│
│ • SYSVOL/GPO   │    │   via SSSD/Realm│    │   mappés        │
└────────────────┘    │ • LDAP sync AD  │    └─────────────────┘
                      └─────────────────┘
```

## Stack technique

| Domaine | Outils & technos |
|---|---|
| **OS serveurs** | Windows Server 2022 Standard · Ubuntu Server 24 LTS |
| **Annuaire & auth** | Active Directory Domain Services · Kerberos · LDAP |
| **Services réseau** | DNS (zone directe + inverse) · DHCP (Win) |
| **Permissions** | NTFS · ABE (Access-Based Enumeration) · modèle **AGDLP** |
| **Politiques** | GPO (mappage de lecteurs, blocage USB) |
| **Linux ↔ AD** | **SSSD** · **realmd** · Samba · adcli |
| **Application** | **Nextcloud** (Snap, HTTPS, LDAP sync) |
| **Documentation** | Suivi technique client, captures, logs |

## Inventaire de l'infrastructure

| Nom machine | Rôle | OS | Services | IP |
|---|---|---|---|---|
| `SRV-LYO-DC-01` | Contrôleur de domaine | Windows Server 2022 | AD DS, DNS, DHCP, RDP, OpenSSH | 192.168.10.10 |
| `SRV-LYO-NXCD-01` | Serveur Nextcloud, membre du domaine | Ubuntu Server 24 LTS | OpenSSH, Nextcloud (Snap), HTTPS, intégration AD (LDAP) | 192.168.10.20 |
| `PCP-LYO-AST-01` | Poste client (assistante) | Windows 11 Pro | Joint au domaine | 192.168.10.51 |

📄 Preuves de configuration jointes :
- [systeminfo Windows DC](docs/windows-systeminfo.txt) — preuve du rôle "Contrôleur principal de domaine"
- [DHCP scope + DNS records](docs/windows-dhcp-dns.txt) — scope, options, enregistrements SRV (Kerberos, LDAP, KPasswd, GC)
- [Realm Ubuntu](docs/ubuntu-realm-status.txt) — preuve de la jonction Kerberos au domaine
- [Services Ubuntu / Nextcloud](docs/ubuntu-services.txt) — statut Apache, MySQL, PHP-FPM, Redis, SSH

## Services réseau configurés

### DHCP

| Paramètre | Valeur |
|---|---|
| Adresse du serveur | 192.168.10.10 |
| Étendue | `Jurisens` |
| Plage distribuée | 192.168.10.51 → 192.168.10.250 |
| Masque | 255.255.255.0 |
| Durée du bail | 8 jours |
| Option Routeur | 192.168.10.1 |
| Option Serveur DNS | 192.168.10.10 |
| Option Nom de domaine | JURISENS.LEX |

### DNS

- Zone directe : `JURISENS.LEX`
- Zone inverse : `10.168.192.in-addr.arpa`
- Enregistrements SRV Kerberos / LDAP / KPasswd / GC (catalogue global) en place
- Enregistrements A : `srv-lyo-dc-01` (192.168.10.10), `srv-lyo-nxcd-01` (192.168.10.20)
- CNAME : `nextcloud` → `srv-lyo-nxcd-01.jurisens.lex`

## Structure de l'Active Directory

Arborescence d'OU conçue pour refléter la structure du cabinet :

```
JURISENS.LEX/
├── Computers/                      (postes hors structure organisée)
├── Domain Controllers/             (SRV-LYO-DC-01)
├── Groupes_domaine_local/          (tous les GDL pour NTFS)
│   ├── GDL_Dossier-Assistants-RW
│   ├── GDL_Dossier-Assistants-RO
│   ├── GDL_Dossier-Avocats-RW
│   ├── GDL_Dossier-Avocats-RO
│   ├── GDL_Dossier-Juristes-RW
│   └── GDL_Dossier-Juristes-RO
├── Serveurs/
│   └── SRV-LYO-NXCD-01             (serveur Ubuntu joint au domaine)
├── Services/
│   ├── Assistants/
│   │   ├── Ordinateurs/  (PCP-LYO-AST-01)
│   │   └── Utilisateurs/ (Jonas DEWAYLOR, GG_Assistants…)
│   ├── Avocats/
│   └── Juristes/
└── Users/
```

## Application du modèle AGDLP

**AGDLP = Account → Global → Domain Local → Permission**

Bonne pratique Microsoft pour découpler les utilisateurs des permissions NTFS et faciliter la gestion à l'échelle :

```
Utilisateur      →  Groupe Global (GG)    →  Groupe Domaine Local (GDL)   →  Permission NTFS
─────────────────────────────────────────────────────────────────────────────────────────
Jonas DEWAYLOR   →  GG_Assistants         →  GDL_Dossier-Assistants-RW    →  Modifier  E:\Partages\Communs\Assistants
                                          →  GDL_Dossier-Avocats-RO       →  Lecture   E:\Partages\Communs\Avocats
```

**Avantage** : pour donner à un nouvel assistant les mêmes accès, il suffit de l'ajouter à `GG_Assistants`. Aucune ACL NTFS à modifier individuellement.

## Partages réseau

| Partage | Chemin local | Permissions (via GDL) |
|---|---|---|
| `\\SRV-LYO-DC-01\Avocats` | E:\Partages\Communs\Avocats | GDL_Dossier-Avocats-RW / -RO |
| `\\SRV-LYO-DC-01\Assistants` | E:\Partages\Communs\Assistants | GDL_Dossier-Assistants-RW / -RO |
| `\\SRV-LYO-DC-01\Juristes` | E:\Partages\Communs\Juristes | GDL_Dossier-Juristes-RW / -RO |
| `\\SRV-LYO-DC-01\Utilisateurs` | E:\Partages\Utilisateurs | Permission par CRÉATEUR PROPRIÉTAIRE |

**ABE (Access-Based Enumeration) activé** sur le partage commun : un utilisateur ne voit que les dossiers auxquels il a accès — pas de fuite d'information sur la structure.

## Stratégies de groupe (GPO)

| Nom | Rôle | Configuration | Cible |
|---|---|---|---|
| `O_Blocage-Peripheriques-Amovibles` | Bloquer USB / CD / DVD / disques externes sur les postes assistants | Configuration ordinateur → Modèles d'administration → Système → Accès au stockage amovible | OU `Services/Assistants/Ordinateurs` |
| `U_Mappage-Lecteur` | Mappage automatique du lecteur `S:` vers `\\SRV-LYO-DC-01\Communs` pour tous les utilisateurs | Configuration utilisateur → Préférences → Mappages de lecteurs | OU `Services` (hérité) |

**Vérification utilisateur** : depuis un poste client Windows 11, l'assistant voit le lecteur `S:` (Dossiers Communs) et `U:` (dossier personnel mappé via l'onglet Profil de l'utilisateur AD). Une tentative d'ouverture du lecteur CD retourne "Accès refusé" → la GPO de blocage est bien appliquée.

## Intégration Ubuntu Server au domaine AD

### Étapes réalisées

1. Installation Ubuntu Server 24 LTS + configuration réseau statique (192.168.10.20)
2. DNS pointé vers le DC (192.168.10.10) pour résoudre `jurisens.lex`
3. Installation des paquets : `sssd-tools`, `sssd`, `libnss-sss`, `libpam-sss`, `adcli`, `samba-common-bin`, `realmd`
4. Découverte du domaine : `realm discover JURISENS.LEX`
5. Jonction : `realm join JURISENS.LEX`
6. Configuration du format de login : `%U@jurisens.lex`
7. Politique de connexion : `allow-realm-logins`

### Preuve (extrait de `realm list`) :

```
JURISENS.LEX
  type: kerberos
  realm-name: JURISENS.LEX
  domain-name: jurisens.lex
  configured: kerberos-member
  server-software: active-directory
  client-software: sssd
  login-formats: %U@jurisens.lex
  login-policy: allow-realm-logins
```

→ Un utilisateur AD peut se connecter en SSH au serveur Ubuntu avec ses identifiants de domaine. Vérifié via `journalctl` : `Accepted password for jurisens from 192.168.10.10 port 65511 ssh2`.

## Déploiement de Nextcloud avec intégration LDAP/AD

| Paramètre | Valeur |
|---|---|
| Mode d'installation | **Snap** (`sudo snap install nextcloud`) |
| Protocole d'accès | **HTTPS** |
| URL | `https://nextcloud.jurisens.lex` |
| Domaine de confiance | `nextcloud` |
| Compte administrateur | `jurisens` |
| **Intégration AD** | ✅ Active via le module LDAP/AD natif Nextcloud |

### Configuration LDAP côté Nextcloud

| Paramètre | Valeur |
|---|---|
| Serveur | `srv-lyo-dc-01.jurisens.lex:389` |
| DN de connexion | `CN=ldap-sync,CN=Users,DC=jurisens,DC=lex` |
| Base DN | `DC=jurisens,DC=lex` |
| Test du DN | ✅ OK |
| Configuration générale | ✅ **OK (vert)** |

**Résultat** : les utilisateurs AD apparaissent automatiquement dans Nextcloud (`Comptes → Tous les comptes`) et s'authentifient avec leurs credentials de domaine — pas de double saisie, pas de mot de passe local.

## Politique de sécurité mise en place

- **Politique de mot de passe** : 12 caractères minimum, complexité activée (maj/min/chiffres/symboles)
- **GPO de blocage des périphériques amovibles** sur les postes assistants (assistants = profil le plus exposé phishing/USB)
- **ABE** activé pour limiter l'énumération des dossiers
- **Modèle AGDLP** pour découpler utilisateurs et permissions
- **Compte de sync LDAP dédié** côté Nextcloud (pas de compte privilégié réutilisé)
- **HTTPS** obligatoire pour l'accès à Nextcloud

## Démarche complète

1. **Analyse du besoin client** : 30 utilisateurs, 3 services (Assistants / Avocats / Juristes), besoin de partages cloisonnés + Nextcloud
2. **Installation et promotion** du Windows Server 2022 en DC (création de la forêt `jurisens.lex`)
3. **Configuration DHCP/DNS** sur le DC (scope, options, zone directe + inverse, vérification des SRV records)
4. **Structuration de l'AD** (création des OU, GG, GDL selon AGDLP)
5. **Création des partages NTFS** et application des permissions via GDL
6. **Création des GPO** et liaison aux bonnes OU
7. **Jonction d'un poste Windows 11** au domaine pour vérification
8. **Installation et configuration Ubuntu Server**
9. **Jonction du serveur Linux au domaine** via realm/SSSD
10. **Installation Nextcloud** + configuration HTTPS + intégration LDAP
11. **Vérifications croisées** : SSH AD, partages mappés via GPO, blocage USB, login Nextcloud avec compte AD

## Difficultés rencontrées et solutions

### Problème 1 — La GPO de mappage de lecteur ne s'appliquait pas

- **Symptôme** : aucun lecteur `S:` après login utilisateur.
- **Cause** : GPO créée mais liée à la mauvaise OU (Computers au lieu de Services).
- **Solution** : déplacement du lien GPO sur l'OU `Services` + héritage activé sur les sous-OU. `gpupdate /force` côté client + déconnexion/reconnexion utilisateur.
- **Leçon** : la GPO de **mappage de lecteur** est une politique **utilisateur** — elle doit cibler une OU contenant des **utilisateurs**, pas des ordinateurs.

### Problème 2 — Jonction Ubuntu au domaine qui échouait

- **Symptôme** : `realm join` retournait une erreur de résolution DNS.
- **Cause** : le serveur Ubuntu pointait encore vers le DNS de la box (8.8.8.8) au lieu du DC.
- **Solution** : modification de la configuration réseau (`/etc/netplan/`) pour pointer **uniquement vers `192.168.10.10`**, et `sudo netplan apply`. Test `nslookup jurisens.lex` OK → relance `realm join`.
- **Leçon** : **un membre AD doit utiliser le DNS du DC comme résolveur principal**. C'est la condition n°1 pour tout fonctionne (Kerberos, SRV records, jonction).

### Problème 3 — Nextcloud LDAP : connexion OK mais 0 utilisateur trouvé

- **Symptôme** : configuration LDAP marquée OK mais l'onglet "Utilisateurs" affichait 0 compte.
- **Cause** : filtre d'objet trop restrictif (filtre par défaut ciblait `objectClass=person` mais pas les utilisateurs AD typiques).
- **Solution** : ajustement du filtre d'utilisateur dans l'onglet "Avancé" + test avec un compte sample → 5 utilisateurs apparaissent (Jonas DEWAYLOR, Sylvio ARCADIEN, Mathilde ESMERY, ldap-sync, jurisens).

## Compétences validées

- Exploiter un annuaire **Active Directory**
- Installer et configurer un **serveur Windows Server 2022**
- Paramétrer et installer de **nouveaux services** (DHCP, DNS)
- Appliquer le **modèle AGDLP** pour la gestion des permissions
- Concevoir et déployer des **GPO** ciblées
- Intégrer un **serveur Linux dans un domaine Active Directory**
- Déployer une application web (**Nextcloud**) avec **authentification fédérée LDAP**
- Rédiger une documentation technique exploitable par un futur intervenant

## Liens

- [← Retour au portfolio](https://github.com/PortetWilfried)
- [Voir le projet 4 — Reconditionnement parc (FOG + AD) →](https://github.com/PortetWilfried/ti-p04-reconditionnement-parc)
- *Projet 6 — Optimisation de la configuration AD — à venir*
