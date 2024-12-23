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


