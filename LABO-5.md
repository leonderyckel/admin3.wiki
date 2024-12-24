Auteurs: Léon de Ryckel, Basile Huwart, Thibault Delime


### Prérequis

Nous allons installer une nouvelle vm appellé monitoring (réferez vous au tp1 la démarche est la meme)

![image](https://github.com/user-attachments/assets/104b28fe-d9d8-4ab8-b1e3-7afd946eb09b)


## Installation et Configuration

### Mise à jour des packages existants

Assurez-vous que tous les packages du système sont à jour :

```bash
sudo apt update && sudo apt upgrade -y
```

Si vous rencontrez des erreurs concernant les dépôts, modifiez le fichier des sources en éditant `/etc/apt/sources.list` :

```bash
sudo nano /etc/apt/sources.list
```

Ajoutez ou remplacez les entrées par :

```
deb http://deb.debian.org/debian bookworm main contrib non-free
deb http://security.debian.org/debian-security bookworm-security main contrib non-free
deb http://deb.debian.org/debian bookworm-updates main contrib non-free
```
![image](https://github.com/user-attachments/assets/248084bf-d36c-4229-9469-f12412a80ec0)


Rafraîchissez ensuite les dépôts :

```bash
sudo apt update
```

---

# Installation de Docker et LibreNMS

---

## Étape 1 : Configuration des dépôts pour Debian
Pour installer Docker, commencez par mettre à jour les sources de votre système Debian.


### Installation des dépendances nécessaires
Installez les paquets requis pour ajouter les dépôts Docker :
```bash
apt install -y apt-transport-https ca-certificates curl software-properties-common
```

---

## Étape 3 : Ajout des dépôts Docker

### Importation de la clé GPG officielle
Ajoutez la clé GPG de Docker avec cette commande :
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### Ajout des dépôts Docker
Ajoutez les dépôts Docker au fichier de configuration des sources :
```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian bookworm stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
```

![image](https://github.com/user-attachments/assets/5813b0d7-8116-45f8-b597-199c6a9747ad)


---

## Étape 4 : Installation de Docker

### Commandes d'installation
Mettez à jour la liste des paquets et installez Docker :
```bash
apt update
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Docker est maintenant installé et prêt à être utilisé.

---

## Étape 5 : Initialisation de LibreNMS avec Docker

### Téléchargement et configuration de LibreNMS

#### Création du répertoire LibreNMS
Créez un dossier pour héberger les fichiers de LibreNMS :
```bash
mkdir librenms
cd librenms
```

#### Téléchargement des fichiers nécessaires
Téléchargez les fichiers depuis le dépôt officiel de LibreNMS :
```bash
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
```

#### Extraction des fichiers téléchargés
Décompressez l'archive :
```bash
unzip master.zip
```

#### Accès au répertoire de configuration
Naviguez jusqu'au dossier contenant les fichiers d'exemple :
```bash
cd docker-master/examples/compose
```

## Étape 6 : Démarrage des conteneurs Docker

Lancez les conteneurs nécessaires pour LibreNMS avec la commande suivante :
```bash
sudo docker compose -f compose.yml up -d
```
![image](https://github.com/user-attachments/assets/3fd5c520-f13e-4baf-9e86-cd265f35d349)
LibreNMS est maintenant configuré et en cours d'exécution.


## Étape 7 : Acceder à Librenms

LibreNMS est accessible via le conteneur Docker. Utilisez l’adresse IP de la machine (par exemple, 10.44.1.11:8000) pour accéder à l’interface web.

Ouvrez votre navigateur et entrez l’URL suivante :

http://192.168.2.2:8000

Créez un compte utilisateur (vous pouvez utiliser l’identifiant admin ou un autre nom d’utilisateur préféré).

Connectez-vous avec vos informations de connexion pour accéder au tableau de bord.

Vous êtes maintenant connecté à LibreNMS et pouvez commencer à surveiller vos systèmes.



![image](https://github.com/user-attachments/assets/c44aabd3-50fd-41c4-a964-e0f595870c00)
![image](https://github.com/user-attachments/assets/93fab7fc-8102-4efd-9d98-c01dbfc75a83)

## Ajout d'une machine Windows dans LibreNMS

Pour intégrer une machine Windows dans LibreNMS, il est nécessaire d’activer le protocole SNMP (Simple Network Management Protocol) sur les ports 161 et 162. Voici les étapes principales :

---

### Étape 1 : Activer SNMP sur Windows

#### Ouvrir le Gestionnaire de serveur

Lancez le Gestionnaire de serveur sur votre machine Windows Server 2022.

#### Installer le service SNMP

1. Naviguez vers : **Ajouter des rôles et fonctionnalités** > **Fonctionnalités**.

   ![Ajout des fonctionnalités](https://github.com/user-attachments/assets/9cf9e117-4a03-4deb-b1fd-c2a827786b10)

   ![Sélection des rôles](https://github.com/user-attachments/assets/7cb1d5bf-0b98-4eb9-b2dd-6223b976d30c)

2. Cochez l’option **Service SNMP** et procédez à l’installation.

#### Configurer le service SNMP

1. Allez dans **Outils** > **Services**.

   ![Outils Services](https://github.com/user-attachments/assets/83619960-963c-4ce6-97a9-a64742fe6f40)

2. Recherchez **Service SNMP**, faites un clic droit et sélectionnez **Propriétés**.

   ![Configuration SNMP](https://github.com/user-attachments/assets/764c7856-561c-41ef-85ef-9a798c3b8f60)

3. Définissez le **Type de démarrage** sur **Automatique**.

4. Sous l’onglet **Sécurité** :
   - Ajoutez un nom de communauté (par exemple, "public").
   - Spécifiez les hôtes autorisés (par exemple, l’IP du serveur LibreNMS).

5. Appliquez les modifications et redémarrez le service SNMP.

   ![Redémarrage SNMP](https://github.com/user-attachments/assets/565caeb2-3e64-45c7-af96-4ed55c8f6bfd)

---

### Étape 2 : Ajouter Windows dans LibreNMS

#### Accéder à l’interface web de LibreNMS

1. Ouvrez un navigateur et connectez-vous à l’adresse IP de votre serveur LibreNMS.

#### Ajouter un nouveau device

1. Allez dans **Device** > **Ajouter un device**.

   ![Ajouter un device](https://github.com/user-attachments/assets/7412f968-34c8-4f47-986f-939b02399d7e)

2. Renseignez les informations de l’appareil (IP, communauté SNMP, etc.).

   ![Informations device](https://github.com/user-attachments/assets/e2994bd0-d2a5-461d-88d2-bc2e9d7c151b)

3. Cliquez sur **Ajouter** pour enregistrer.

   ![Enregistrement device](https://github.com/user-attachments/assets/44cf44ba-106e-457c-a883-d0f6081cfd6d)

#### Configurer les paramètres supplémentaires

1. Renommez l’équipement et ajustez les paramètres (hostname, IP, etc.).

   ![Renommer device](https://github.com/user-attachments/assets/a00c30e5-72f3-440f-a328-26d0a6dec57b)

   ![Paramètres supplémentaires](https://github.com/user-attachments/assets/010ca662-9b13-49f8-9808-b59e374194a6)

---

### Résultat

Votre machine Windows est maintenant intégrée dans LibreNMS et prête à être monitorée.



### Ajout des Proxmox

Installation et configuration de SNMP sur Proxmox

Configurer les dépôts :
Modifiez le fichier /etc/apt/sources.list pour inclure les dépôts nécessaires :
```bash
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
deb http://security.debian.org/debian-security bookworm-security main contrib
```
Installer SNMP :
Exécutez les commandes suivantes :
```bash
apt update
apt install snmp snmpd snmp-mibs-downloader -y
```
Configurer SNMP :
Modifiez le fichier /etc/snmp/snmpd.conf pour inclure :
```bash
agentAddress udp:161
rocommunity public default
rocommunity6 public default
```
Redémarrer SNMP et configurer le pare-feu :
```bash
systemctl restart snmpd
iptables -A INPUT -p udp --dport 161 -j ACCEPT
```


* Ajouter Proxmox dans LibreNMS

Connectez-vous à l’interface de LibreNMS.

Ajoutez les informations SNMP de Proxmox dans la section device> Ajouter un device.




Laissez LibreNMS effectuer une découverte et un polling pour collecter les données.

![image](https://github.com/user-attachments/assets/0c7f5b82-a8a6-4b46-8a80-51dc4fa24eae)

On effectue la meme chose pour le second hyperviseur
![image](https://github.com/user-attachments/assets/745b6392-eaa0-49f8-99e5-0b8511139dc8)


### Synthèse SNMP
# SNMP (Simple Network Management Protocol)

## Qu'est-ce que le SNMP ?

Le protocole **SNMP** (Simple Network Management Protocol) fait partie de la famille TCP/IP, plus précisément au niveau de la couche application. Il permet d'échanger des informations de gestion entre des dispositifs réseau. En d'autres termes, il est couramment utilisé pour surveiller et administrer les équipements connectés dans un réseau.

---

## Principes de base du SNMP

Les systèmes de gestion SNMP reposent sur plusieurs éléments principaux :
- **Superviseur** (Manager)
- **Nœuds** (Nodes)
- **Agents SNMP**
- **MIB** (Management Information Base)
- **OID SNMP** (Object Identifiers)
- Une base de données pour la gestion informatique

---

## La MIB

La **MIB** (Management Information Base) définit comment les données sont structurées et échangées dans le système SNMP. Chaque agent SNMP dispose d'une base de données unique contenant des informations sur l'appareil surveillé. Cette base agit comme un point de référence partagé entre l'agent et le gestionnaire SNMP.

![mib-tree-colorful](https://github.com/user-attachments/assets/f85d1c9d-3ef0-4a45-80f6-7f79f4b9007b)



---

## Les OID SNMP

Les **OID** (Object Identifiers) attribuent une adresse unique à chaque composant afin qu'il puisse être identifié par le système. On distingue deux types principaux d'OID :
1. **Objets scalaires** : Définis par une seule instance.
2. **Objets organisés en tableaux** : Groupés dans des tables MIB.

Voici une vue générale de l'arborescence des OID :

![3-s2 0-B9780123744616000136-gr3](https://github.com/user-attachments/assets/5ba01a6d-6f24-4abb-8706-df449f31ec20)



---

## Community Strings

Les **community strings** servent à authentifier les communications entre le manager et les agents SNMP dans les versions SNMPv1 et SNMPv2. Elles fonctionnent comme un identifiant et un mot de passe pour accéder à un agent SNMP. Cependant, elles ont été remplacées avec l'introduction de SNMPv3.


![what-are-SNMP-community-strings](https://github.com/user-attachments/assets/2d836072-bd12-420e-aadd-8bc5bec44d46)


---

## SNMPv3 : Améliorations et Sécurité

La version 3 de SNMP apporte une authentification basée sur les utilisateurs et des protocoles de chiffrement, offrant une meilleure sécurité. Elle introduit les avantages suivants :
- **Intégrité des données** : Protection contre les modifications (par exemple, en cas d'attaque de type MIM).
- **Authentification** : Garantie que les messages proviennent bien de la source attendue.
- **Confidentialité** : Protection des communications contre les interceptions.

Le **User-Based Security Model (USM)**, utilisé dans SNMPv3, remplace les community strings par une authentification basée sur des utilisateurs. Chaque utilisateur possède une clé unique utilisée pour générer un hash ajouté à chaque message.

---

## SNMP Traps

Les **SNMP Traps** permettent à un agent de notifier le gestionnaire d'événements importants sans attendre une requête explicite. Ces notifications sont caractérisées par :
- Un **événement déclencheur**
- Une **configuration spécifique** sur l'équipement
- Des **requêtes asynchrones**

Les traps peuvent être de deux types :
1. **Traps standards** : Définis par le RFC 1215 (par exemple, coldStart, warmStart, linkDown, linkUp, etc.).
2. **Traps spécifiques à l'entreprise** : Adaptés à des besoins particuliers.

---
