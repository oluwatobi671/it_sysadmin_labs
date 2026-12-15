# Lab 01 - Active Directory

## Objectif
Monter de zéro un petit environnement d'entreprise : un contrôleur de domaine Windows Server avec Active Directory et DNS, puis des utilisateurs, des groupes, des partages de fichiers sécurisés, des GPO et un poste client joint au domaine. J'applique ensuite des mesures de durcissement.

Ce lab sert de base aux deux suivants (pfSense/VLAN et Wazuh).

## Environnement
| Élément | Détail |
|---|---|
| Hyperviseur | Oracle VirtualBox |
| Serveur | `DC01` : Windows Server 2022 Standard Evaluation (Desktop Experience), 2 vCPU, 2 Go de RAM, disque de 50 Go |
| Réseau | Réseau interne VirtualBox `LAN-LAB` (isolé du Wi-Fi), plage 192.168.10.0/24 |
| Adresse de DC01 | 192.168.10.10/24 (statique) |
| DNS | DC01 lui-même (192.168.10.10) |

## Schéma
*(à ajouter : schéma du réseau avec DC01 et, plus tard, les postes clients)*

## Étapes réalisées

### 1. Préparation de la machine virtuelle
- Vérification de la virtualisation dans le BIOS (Gestionnaire des tâches > Performance > UC).
- Installation de VirtualBox.
- Téléchargement de l'ISO d'évaluation de Windows Server 2022 (180 jours) depuis le Centre d'évaluation Microsoft.
- Création de la VM `DC01` avec une carte réseau en mode **Réseau interne** (`LAN-LAB`).
- Installation en mode manuel (sans l'installation automatique de VirtualBox) pour comprendre chaque étape.

### 2. Installation de Windows Server
- Choix de l'édition **Standard (expérience de bureau)** pour disposer de l'interface graphique.
- Installation des **Guest Additions** (résolution d'écran, souris, presse-papiers partagé).

### 3. Configuration de base
- Renommage du serveur en `DC01`.
- Configuration d'une **IP statique** :
  - IP : 192.168.10.10
  - Masque : 255.255.255.0
  - Passerelle : aucune pour le moment (le routeur viendra avec pfSense)
  - DNS : 192.168.10.10
- Correction du **fuseau horaire** (UTC+01:00 Paris).
- Snapshot : `01-DC01-installation-propre`.

### Vérification
```powershell
ipconfig /all
ping 192.168.10.10
```
Résultat : nom `DC01`, IP 192.168.10.10, 4 réponses sur 4 au ping, 0 % de perte.

![ipconfig](screenshots/01-ipconfig.png)
![Server Manager](screenshots/02-server-manager.png)

### 4. Installation d'Active Directory et création du domaine

**Concepts mis en pratique :** Active Directory est l'annuaire central de l'entreprise (comptes, groupes, ordinateurs). Un **domaine** est le périmètre qu'il gère. Le **contrôleur de domaine** (DC) vérifie les connexions. AD dépend entièrement du **DNS** pour que les machines retrouvent le DC.

**Étapes :**
1. Installation du rôle **Active Directory Domain Services** depuis le Gestionnaire de serveur (Ajouter des rôles et fonctionnalités).
2. Promotion de `DC01` en contrôleur de domaine : création d'une **nouvelle forêt** `lab.local`, avec le serveur DNS et le catalogue global.
3. Définition d'un mot de passe **DSRM** (mode de restauration des services d'annuaire), conservé dans un gestionnaire de mots de passe.
4. Redémarrage automatique. Connexion ensuite avec `LAB\Administrator`.
5. Snapshot : `02-domaine-lab-local-cree`.

### 5. Vérification

```powershell
Get-ADDomain
dcdiag
nslookup lab.local
```

- `Get-ADDomain` confirme le domaine `lab.local` (NetBIOS : `LAB`), le niveau fonctionnel Windows Server 2016, et que `DC01.lab.local` porte les rôles PDC Emulator, RID Master et Infrastructure Master.
- `nslookup lab.local` résout bien vers `192.168.10.10`.
- `dcdiag` : tous les tests critiques réussissent (Connectivity, Advertising, Replications, SysVolCheck, KnowsOfRoleHolders, RidManager, NetLogons, Services, tests de partitions et tests d'entreprise). Deux tests échouent : `DFSREvent` et `SystemLog` (voir « Difficultés rencontrées »).
- Dans le Gestionnaire DNS, la zone `lab.local` (et `_msdcs.lab.local`) a été créée automatiquement avec le domaine. Elle contient l'enregistrement NS et l'enregistrement A de `DC01` (192.168.10.10), ainsi que les enregistrements SRV (`_tcp`, `_udp`, `_sites`) que les clients utilisent pour localiser le contrôleur de domaine.

![Get-ADDomain](screenshots/03-get-addomain.png)
![nslookup](screenshots/04-nslookup.png)
![Utilisateurs et ordinateurs Active Directory](screenshots/05-aduc.png)
![Gestionnaire DNS](screenshots/06-dns-manager.png)
![dcdiag, première partie](screenshots/07-dcdiag-1.png)
![dcdiag, seconde partie](screenshots/08-dcdiag-2.png)

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Écran avec une liste numérotée (SConfig) et aucune interface graphique | J'avais installé l'édition **Server Core** (sans « expérience de bureau ») | Suppression des partitions, réinstallation en choisissant Standard (expérience de bureau) |
| Barre de menus VirtualBox disparue, impossible d'envoyer Ctrl+Alt+Suppr | Barre de menus masquée | Raccourci **Ctrl droite + Suppr**, puis réaffichage de la barre depuis le menu Écran |
| Heure du serveur décalée de 9 heures | Fuseau horaire Pacific Time par défaut | Passage en UTC+01:00 Paris (important pour Kerberos et la cohérence des journaux) |
| Événements 41 (Critical) et 6008 (Error) dans l'Observateur d'événements | Arrêt brutal de la VM pendant une manipulation | Sans conséquence ; j'éteins désormais la VM proprement depuis Windows |
| `nslookup` affiche « DNS request timed out » et `Server: UnKnown` alors que la résolution fonctionne | `nslookup` cherche le nom de son serveur DNS (`::1`) par recherche inversée, et aucune zone inverse n'existe encore | Sans conséquence ; je crée une zone de recherche inversée avec la mise en place du DHCP |

## Ce que j'ai appris
- La différence entre **Server Core** et **Desktop Experience**.
- Pourquoi un serveur doit avoir une **IP statique**.
- Pourquoi on définit le DNS du serveur sur lui-même avant de créer le domaine.
- L'intérêt des **snapshots** pour revenir à un état sain.
- La différence entre un domaine, une forêt et un contrôleur de domaine.
- Pourquoi AD ne fonctionne pas sans DNS.
- Ce que sont les rôles FSMO (PDC Emulator, RID Master, Infrastructure Master) et qu'un seul DC les porte tous.
- Lire un message de `nslookup` : une réponse valide peut s'accompagner d'une erreur liée à la recherche inversée.
- Lire une sortie de `dcdiag` et distinguer une vraie panne d'AD d'une erreur de journal sans lien avec l'annuaire.
- Un test en échec doit être expliqué dans la documentation, pas caché.

## Suite du lab
- [x] Installer le rôle AD DS et créer le domaine `lab.local`
- [x] Vérifier avec `dcdiag` et `nslookup`
- [ ] Créer les unités d'organisation, utilisateurs et groupes (RH, IT, Finance)
- [ ] Créer les dossiers partagés avec permissions NTFS (modèle AGDLP)
- [ ] Configurer le DHCP
- [ ] Joindre un client Windows 11 au domaine
- [ ] Appliquer des GPO
- [ ] Ajouter un second contrôleur de domaine, sauvegarde/restauration
- [ ] Durcir la configuration (CIS, LAPS, SMBv1)
- [ ] Scripts PowerShell de création d'utilisateurs en masse