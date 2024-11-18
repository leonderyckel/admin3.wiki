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

* Hyperviseur principal : Maintenez les configurations existantes, notamment les interfaces réseau attachées aux bridges à des fins de gestion et de connectivité Internet.

* Second hyperviseur : Installez Proxmox et attribuez une adresse IP différente de celle du premier hyperviseur en ajoutant 200 au dernier octet de l’adresse IP (pour nous par exemple, 172.16.0.31 → 172.16.0.231).

* Repositories Proxmox : Remplacez les dépôts par des repositories non payants pour recevoir les mises à jour de sécurité.