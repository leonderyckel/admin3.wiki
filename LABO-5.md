Auteurs: Léon de Ryckel, Basile Huwart, Thibault Delime


### Prérequis

Nous allons installer une nouvelle vm appellé monitoring (réferez vous au tp1 la démarche est la meme)

![image](https://github.com/user-attachments/assets/104b28fe-d9d8-4ab8-b1e3-7afd946eb09b)

###  Monitoring LibreNMS

* Mise à jour des packages sur Debian

modifiez le fichier `/etc/apt/sources.list` avec la commande suivante :
<pre>
nano /etc/apt/sources.list
</pre>

Ensuite, remplacez les lignes existantes par :
<pre>
deb http://deb.debian.org/debian bookworm main contrib non-free
deb http://security.debian.org/debian-security bookworm-security main contrib non-free
deb http://deb.debian.org/debian bookworm-updates main contrib non-free
</pre>

![image](https://github.com/user-attachments/assets/248084bf-d36c-4229-9469-f12412a80ec0)


Sauvegardez le fichier et relancez la commande suivante pour mettre à jour les packages :
<pre>
apt update
</pre>


