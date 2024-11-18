# Labo 2

### 1. Introduction

Pour ce labo nous avons exploré les concepts de clustering et de SAN. L'objectif principal était de mettre en place un cluster de deux hyperviseurs Proxmox et d’implémenter un SAN pour le stockage partagé. Ce laboratoire permet d’acquérir des compétences pratiques dans la gestion d’infrastructures virtuelles complexes, avec des applications concrètes en répartition de charge, haute disponibilité, et scalabilité.

### 2. Préparatifs

2.1 Configuration des hyperviseurs Proxmox

Deux machines virtuelles Debian ont été préparées à l’avance. L’installation de Proxmox a été réalisée sur ces machines, en s’assurant que les interfaces réseau et les configurations de base soient conformes aux exigences. Les configurations des interfaces incluent l'attribution d'adresses IP statiques, ainsi que la connexion aux réseaux de gestion et de stockage.

2.2 Configuration réseau

Pour chaque hyperviseur, nous avons créé un tableau récapitulatif listant les interfaces réseau, leurs adresses MAC, leurs dénominations Linux et leurs associations avec les ponts Proxmox. Cela permet une gestion structurée des interfaces et évite toute confusion lors de la configuration des ponts réseau.


Nom du pont | Interface Linux | Rôle
-- | -- | --
vmbr0 | enp0s3 | Management
vmbr1 | enp0s8 | SAN
vmbr2 | enp0s9 | Migration

#### **2.3 Désactivation des limitations des dépôts payants**

Pour accéder aux mises à jour de sécurité sans frais, les dépôts Proxmox payants ont été remplacés par des dépôts open source. Les commandes suivantes ont été exécutées sur chaque hyperviseur :

```bash
rm -r /etc/apt/sources.list.d/*
echo "deb http://ftp.debian.org/debian bookworm main contrib" > /etc/apt/sources.list
echo "deb http://ftp.debian.org/debian bookworm-updates main contrib" >> /etc/apt/sources.list
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" >> /etc/apt/sources.list
echo "deb http://security.debian.org/debian-security bookworm-security main contrib" >> /etc/apt/sources.list
```

Un test de connectivité a ensuite été réalisé pour valider la bonne mise à jour des paquets.

---

### **3. Mise en place des réseaux**

#### **3.1 Création des ponts réseaux**

Trois nouveaux ponts Linux ont été configurés pour chaque hyperviseur :

- **SAN** : Utilisé pour le stockage, configuré avec un MTU de 9000 pour activer les jumbo frames, et une adresse IP de la forme `10.250.HYPID.GID`. Cela permet une optimisation des performances du trafic SAN.
- **Migration (mig)** : Utilisé pour le trafic de migration des VMs. Chaque pont a une adresse IP unique basée sur le groupe et l’hyperviseur.
- **LAN** : Réseau local des VMs. Aucun paramètre IP n’a été attribué, mais les VLANs ont été activés pour une communication segmentée.

| Pont | Adresse IP      | MTU  | Rôle          |
| ---- | --------------- | ---- | ------------- |
| SAN  | `10.250.1.1/24` | 9000 | Stockage      |
| mig  | `10.250.1.2/24` | 1500 | Migration     |
| LAN  | `N/A`           | 1500 | Communication |

#### **3.2 Validation**

Les configurations réseaux ont été appliquées sur chaque hyperviseur, et la connectivité entre eux a été testée avec des commandes de ping. Des captures d'écran des tests ont été prises pour confirmer les résultats.

---

### **4. Création du cluster**

#### **4.1 Création sur le premier hyperviseur**

Un cluster a été créé sur le premier hyperviseur via l’interface graphique de Proxmox :

- **Chemin** : `Datacenter > Cluster > Create Cluster`.
- **Nom du cluster** : `cluster-GID`.
- **Réseau utilisé** : Pont de migration (`mig`).

#### **4.2 Jonction du second hyperviseur**

Le second hyperviseur a rejoint le cluster en utilisant les informations de jonction (“Join Information”) obtenues depuis le premier. La jonction a été réalisée via `Datacenter > Cluster > Join Cluster`. Une fois le cluster configuré, les tests de migration ont confirmé la connectivité des deux hyperviseurs.

---

### **5. Configuration du SAN**

#### **5.1 Mise en place de l’espace iSCSI**

Un espace iSCSI a été créé sur le cluster :

- **Chemin** : `Datacenter > Storage > Add > iSCSI`.
- **Portail** : `10.250.HYPID.1`.
- **Cible** : Identifiée par le groupe.
- **Noeuds** : Tous les noeuds (“All”).

#### **5.2 Configuration du volume LVM**

Un volume logique LVM a été configuré pour utiliser l’espace iSCSI :

- **Chemin** : `Datacenter > Storage > Add > LVM`.
- **Volume de base** : Numéro correspondant au groupe.
- **Options** : Partagé (“Shared”) et accessible par tous les noeuds.

Cette configuration assure une redondance et une tolérance aux pannes pour le stockage partagé.

---

### **6. Migration de machines virtuelles**

#### **6.1 Configuration des VMs**

Les ponts réseaux des VMs ont été modifiés pour utiliser le pont local “lan”. Les connexions réseau ont

