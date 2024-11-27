# Labo 2

Contributeurs: Basil Huwart, Thibault Delime, Léon de Ryckel groupe 31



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

### 3.Mise en place des bridges réseau
![Capture d’écran 2024-11-18 163644](https://github.com/user-attachments/assets/1153d33f-b349-43fd-8ed8-bf82fae7f26c)


Interface réseau | MAC adresse | Bridge Linux associé | Pont hyperviseur
-- | -- | -- | -- 
enp6s18 | bc:24:11:6c:4d:62 | vmbr0 | vmbr0 
enp6s19 | bc:24:11:66:2E:E3 | migration | vmbr1
enp6s20 | bc:24:11:78:AF:DA | san | vmbr2
enp6s21 | bc:24:11:B9:CE:07 | lan | vmbr3

Pour permettre la communication et la gestion des hyperviseurs, trois nouveaux bridges Linux doivent être créés sur chaque hyperviseur :
le réseau de gestion de Proxmox est déjà en place et configuré. Du côté des machines virtuelles, ce réseau est identifié sous le nom de vmbr0 et permet notamment d'assurer une connexion à Internet.

**Bridge SAN**

Le réseau de stockage SAN est un pont reliant les deux nœuds à un espace de stockage mutualisé. Ce pont joue un rôle crucial en assurant une gestion centralisée et une optimisation des ressources entre les hyperviseurs. Pour correctement lier ce pont à l'interface réseau correspondante (par exemple, enp6s20), il est nécessaire d'augmenter la valeur du MTU de 1500 octets (par défaut) à 9000 octets.

**Pour la configuration du pont SAN :\n**

Sur le premier hyperviseur, attribuez l'adresse IP 10.250.2.31
![Capture d’écran 2024-11-18 165539](https://github.com/user-attachments/assets/d531a877-0ae1-45f0-ab7c-d802d80ca414)

Sur le second hyperviseur, utilisez l'adresse IP 10.250.2.231.
![Capture d’écran 2024-11-18 165604](https://github.com/user-attachments/assets/2314057d-da9c-4661-8532-5377c4dec773)
Le pont san est relié à l'interface physique connectée au réseau SAN. Une fois configuré, appliquez les paramètres pour activer cette nouvelle architecture réseau optimisée.

**Bridge Migration**

Le réseau de migration, appelé migration, est un pont qui relie les deux nœuds pour permettre le transfert des machines virtuelles et la création du cluster entre les hyperviseurs. Ce pont joue un rôle essentiel en facilitant les opérations de migration des VMs, assurant une gestion fluide et efficace des ressources partagées.

Pour la configuration du pont Migration :

Sur le premier hyperviseur, attribuez l'adresse IP 10.250.3.31
![Capture d’écran 2024-11-18 170726](https://github.com/user-attachments/assets/06097a96-7bee-4c29-ab14-6597a0638a84)


Sur le second hyperviseur, utilisez l'adresse IP 10.250.3.231


![Capture d’écran 2024-11-18 170658](https://github.com/user-attachments/assets/78a11ef2-be99-4457-a4aa-ca306e7c72ca)


**Bridge LAN**

Le réseau local, appelé lan, est un pont utilisé pour permettre la communication directe entre les machines virtuelles des deux hyperviseurs. Ce pont est essentiel pour assurer des échanges rapides et efficaces entre les VMs, indépendamment de leur emplacement physique. l’option "VLAN aware" est activée pour permettre la gestion des VLANs. Enfin, le bridge est relié à l’interface physique connectée au réseau local (lan) via les "Bridge ports".

**Pour la configuration du pont LAN :**


![Capture d’écran 2024-11-18 170939](https://github.com/user-attachments/assets/37f81f11-b22c-4a25-8292-74fbf4d6aec9)

### 4. Cluster

Pour la création du cluster :

Création du cluster sur le premier hyperviseur (127.16.0.31) :

* Connectez-vous à l'interface Proxmox du premier hyperviseur.
* Accédez à Datacenter > Cluster.
* Cliquez sur le bouton "Create Cluster".
* Choisissez un nom pour le cluster, par exemple, cluster-<31>.
* Sélectionnez le réseau de migration (migration) comme réseau dédié au cluster.

![Capture d’écran 2024-11-18 171952](https://github.com/user-attachments/assets/9695ef89-44b5-4452-9a18-8be15dc98b61)

* Une fois le cluster créé, Il faut maintenant stocker la clé du cluster (Join Information)

![Capture d’écran 2024-11-18 172102](https://github.com/user-attachments/assets/96806e9f-b6fc-4eac-9ed4-5378d52258c2)

Nous nous connectons ensuite sur le second hyperviseur (127.16.0.231) pour que celui-ci rejoigne le cluster en y déposant la clé (Datacenter > Cluster > Join Cluster).

![Capture d’écran 2024-11-18 173343](https://github.com/user-attachments/assets/249a0f8b-f7c9-4d51-a30e-2d89b844b68c)
![Capture d’écran 2024-11-18 173546](https://github.com/user-attachments/assets/4477608c-47a6-441a-84fb-174c031c4672)


Une fois cette configuration effectuée, chaque hyperviseur pourra accéder à l'autre via son interface, permettant une gestion centralisée et une communication transparente entre les deux nœuds.

### 5. SAN
La configuration du SAN commence par la mise en place d’un espace iSCSI. Rendez-vous dans le menu Datacenter, cliquez sur l’onglet Storage, puis sur "Add", et sélectionnez l’option "iSCSI".

Un menu contextuel s’ouvre pour configurer l’espace iSCSI avec les paramètres suivants :\n

Portal : Définissez l’adresse de la passerelle par défaut sur 10.250.3.1, où le "3" représente le numéro de l’hyperviseur en cours de configuration. <br>
Nodes : Réglez cette option sur "All (No restrictions)" afin que tous les nœuds du cluster puissent accéder à cet espace. <br>
Target : Choisissez la cible correspondant à votre numéro de groupe (par exemple, Iqn.2005-10.org.freenas.ctf:group31). <br>

![Capture d’écran 2024-11-18 174532](https://github.com/user-attachments/assets/a136453d-7d45-48ff-9c85-c9ebcefe550e)

Une fois l’espace iSCSI configuré, procédez à la création d’un espace LVM pour gérer le stockage des disques virtuels. Retournez dans le menu Datacenter > Storage, cliquez sur "Add", puis sélectionnez l’option "LVM".
Ensuite, procédez à la création d’un volume LVM pour stocker les disques virtuels. Retournez dans Datacenter > Storage et cliquez à nouveau sur "Add", puis sélectionnez l'option "LVM".
Un autre menu contextuel s'ouvre avec plusieurs champs à remplir : ID, Base Storage, Base Volume, Volume Group, Content, Nodes, Enable, Shared, et Wipe Removed Volumes.

Base Storage : Sélectionnez l’espace iSCSI que vous venez de configurer.
Base Volume : Choisissez le volume correspondant à votre groupe (32).
Shared : Cochez cette option pour activer le partage entre nœuds.
Nodes : Assurez-vous que l'option est réglée sur "All (No restrictions)".
Une fois ces étapes terminées, le SAN sera prêt à être utilisé pour héberger les disques virtuels des machines configurées dans le cluster.

![Capture d’écran 2024-11-18 174554](https://github.com/user-attachments/assets/987425c0-9583-420b-a38f-9fb3d986b4da)

### 6. Migration de machines virtuelles

Nous allons procéder à la migration de l’une de nos machines virtuelles, actuellement hébergée sur l’hyperviseur "hyp-stu-311", vers "hyp-stu-312" dans le but d’optimiser la répartition des charges. La machine concernée par cette opération est notre vm 102.

Pour commencer, il suffit de faire un clic droit sur VM2 et de sélectionner l’option "Migrate".

Dans la fenêtre qui s’ouvre, l’option "Target node" permet de spécifier le nœud du cluster vers lequel migrer vm 102. Nous choisissons ici "hyp-stu-312".

Cependant, il est possible que le bouton "Migrate" soit désactivé en raison de la présence d’un "local CD/DVD" attaché à la VM. Pour résoudre ce problème, il faut accéder à l’onglet "Hardware" de vm 102, sélectionner l’option "CD/DVD Drive", et choisir "Do not use any media".

Une fois cette modification effectuée, le bouton "Migrate" devient actif. Nous pouvons alors lancer la migration vers "hyp-stu-312".

Lorsque l’opération est terminée et que le message "TASK OK" s’affiche, cela confirme que VM102 a bien été migrée sur "hyp-stu-312" tout en restant fonctionnelle.


