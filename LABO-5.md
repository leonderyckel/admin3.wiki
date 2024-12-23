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

### Modification du fichier des sources

Exécutez la commande suivante pour éditer le fichier des sources :
```bash
nano /etc/apt/sources.list
```

Ajoutez les lignes suivantes à ce fichier :
```bash
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main contrib non-free non-free-firmware
```

---

## Étape 2 : Mise à jour et installation des paquets requis

### Mise à jour des paquets
Mettez à jour la liste des paquets disponibles avec :
```bash
apt update
```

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

### Configuration des fichiers nécessaires
Modifiez le fichier `.env` pour définir un mot de passe MySQL personnalisé.

---

## Étape 6 : Démarrage des conteneurs Docker

Lancez les conteneurs nécessaires pour LibreNMS avec la commande suivante :
```bash
sudo docker compose -f compose.yml up -d
```

LibreNMS est maintenant configuré et en cours d'exécution.




