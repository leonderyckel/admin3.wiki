# Labo 2

### 1.Introduction

Ce laboratoire s'inscrit dans le cadre du cours d’administration des réseaux et vise à introduire les concepts de clustering et de Storage Area Network (SAN). L’objectif est de mettre en place un cluster Proxmox fonctionnel composé de deux hyperviseurs et de configurer un espace SAN accessible par les deux nœuds pour mutualiser les ressources de stockage. Le succès du laboratoire sera validé lorsque deux machines virtuelles situées sur des hyperviseurs différents pourront communiquer entre elles.

### 2.Prérequis

**Matériel et logiciels requis**

* Deux machines virtuelles Debian préexistantes.

* Un nouvel hyperviseur Proxmox à installer.

* Connexion à un SAN (via iSCSI).

Accès à une infrastructure réseau avec possibilité de configurer des bridges Linux.

**Configuration initiale**

Avant de commencer, il est essentiel de configurer les hyperviseurs comme suit :

* Hyperviseur principal : Nous allons maintenir les configurations existantes, notamment les interfaces réseau attachées aux bridges à des fins de gestion et de connectivité Internet.

* Second hyperviseur : Installation de Proxmox et attribution d'une adresse IP différente de celle du premier hyperviseur en ajoutant 200 au dernier octet de l’adresse IP (pour nous par exemple, 172.16.0.31 → 172.16.0.231).

* Installation et configuration initiale des hyperviseurs. Deux hyperviseurs nommés hyp-stu-311 et hyp-stu-312 ont été configurés. Lors de l’installation de Proxmox, les dépôts payants ont été désactivés afin de permettre l’accès aux mises à jour de sécurité sans frais supplémentaires. Les commandes suivantes ont été exécutées sur chaque hyperviseur :

<pre> rm -r /etc/apt/sources.list.d/*
echo "deb http://ftp.debian.org/debian bookworm main contrib" > /etc/apt/sources.list
echo "deb http://ftp.debian.org/debian bookworm-updates main contrib" >> /etc/apt/sources.list
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" >> /etc/apt/sources.list
echo "deb http://security.debian.org/debian-security bookworm-security main contrib" >> /etc/apt/sources.list </pre>

### Mise en place des bridges réseau
![Capture d’écran 2024-11-18 163644](https://github.com/user-attachments/assets/1153d33f-b349-43fd-8ed8-bf82fae7f26c)

Pour permettre la communication et la gestion des hyperviseurs, trois nouveaux bridges Linux doivent être créés sur chaque hyperviseur :


Interface réseau | MAC adresse | Bridge Linux associé | Pont hyperviseur
-- | -- | --
enp6s18 | bc:24:11:6c:4d:62 | vmbr0 | vmbr0 
enp6s19 | bc:24:11:66:2E:E3 | migration | vmbr1
enp6s20 | bc:24:11:78:AF:DA | san | vmbr2
enp6s21 | bc:24:11:B9:CE:07 | lan | vmbr3

<!--EndFragment-->
</body>
</html>


**Bridge SAN**
