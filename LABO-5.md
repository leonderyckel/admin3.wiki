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

### Installation des dépendances

Pour installer toutes les dépendances nécessaires :

```bash
sudo apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois -y
```

---

### Création d’un utilisateur LibreNMS

Créez un utilisateur dédié pour LibreNMS avec les commandes suivantes :

```bash
sudo useradd librenms -d /opt/librenms -M -r -s $(which bash)
```

---

### Téléchargement de LibreNMS

Clonez le répertoire officiel de LibreNMS dans `/opt` :

```bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

Ajustez les permissions :

```bash
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

---

### Installation des Dépendances PHP

Passez à l’utilisateur “librenms” et installez les dépendances PHP :

```bash
sudo su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

---

### Configuration de MariaDB

Modifiez la configuration de MariaDB :

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez les lignes suivantes dans la section `[mysqld]` :

```
innodb_file_per_table=1
lower_case_table_names=0
```
![image](https://github.com/user-attachments/assets/f5b719be-4efc-4e2b-a0b6-588ea8ed6678)

Appliquez les changements :

```bash
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```

Créez une base de données et un utilisateur pour LibreNMS :

```bash
sudo mysql -u root -p
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
exit
```

---

### Configuration de PHP-FPM

Créez un fichier de configuration PHP-FPM spécifique :

```bash
sudo cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
sudo nano /etc/php/8.2/fpm/pool.d/librenms.conf
```

Modifiez les paramètres comme suit :

```
[librenms]
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

Redémarrez PHP-FPM :

```bash
sudo systemctl restart php8.2-fpm
```

---

### Configuration de Nginx

Créez un Virtual Host pour LibreNMS :

```bash
sudo nano /etc/nginx/sites-enabled/librenms.vhost
```

Ajoutez la configuration suivante :

```
server {
 listen      80;
 server_name librenms.example.com;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
```

Supprimez la configuration par défaut de Nginx et redémarrez le service :

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

---

### Configuration de SNMPD

Configurez SNMPD pour permettre le monitoring :

```bash
sudo cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
sudo nano /etc/snmp/snmpd.conf
```

Remplacez `RANDOMSTRINGGOESHERE` par `monitoring`. Ajoutez le script de détection :

```bash
sudo curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
sudo chmod +x /usr/bin/distro
```

Redémarrez SNMPD :

```bash
sudo systemctl enable snmpd
sudo systemctl restart snmpd
```

---

### Cron Job et Scheduler

Ajoutez une tâche Cron pour les scripts de maintenance :

```bash
sudo cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
```

Activez le Scheduler pour les tâches récurrentes :

```bash
sudo cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
sudo systemctl enable librenms-scheduler.timer
sudo systemctl start librenms-scheduler.timer
```

---

### Configuration de Logrotate

Ajoutez la rotation des journaux pour éviter qu’ils ne deviennent trop volumineux :

```bash
sudo cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```

---

Votre installation de LibreNMS est maintenant terminée et fonctionnelle ! Vous pouvez accéder à l’interface web pour finaliser la configuration.


![image](https://github.com/user-attachments/assets/11f7dc43-0861-4a58-974e-cc38e8871525)

