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

*  Installation des packages requis
installer les packets nécessaires pour créer et configurer le serveur LibreNMS en exécutant la commande suivante :

<pre>
apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois
</pre>

* Téléchargement de LibreNMS
Nous allons ensuite telecharger LibreNMS dans le répertoire "/opt"  :
<pre>
cd /opt
git clone https://github.com/librenms/librenms.git
</pre>

on crée un utilisateur
<pre>
/usr/sbin/useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
</pre>

