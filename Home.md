Contributeurs: Basil Huwart, Thibault Delime, Léon de Ryckel groupe 31

## Rapport Tp1 (fais le 22/10)

###  1. Introduction
Ce rapport détaille les étapes de réalisation du premier laboratoire qui consiste à installer l'hyperviseur Proxmox, à configurer un environnement réseau virtuel et à interconnecter plusieurs machines virtuelles. L'objectif final de ce laboratoire est que les 3 machines puissent communiquer entre elles via l'une d'elle qui sera le routeur.
Nous avons procédé à l'installation de Proxmox  à la création des vm, à la configuration du réseau via des bridges Linux, et à l'interconnexion de ces vm à travers une machine faisant office de routeur.

###  2. Description de l'infrastructure
L'infrastructure que nous avons mise en place se compose de :
* **Proxmox** : un hyperviseur de type 1 qui nous permet de gérer plusieurs machines virtuelles sur un même serveur physique.
* **Machines virtuelles** : trois VMs ont été créées, deux connectées à des réseaux virtuels distincts, et une jouant le rôle de routeur entre ces réseaux.
* **Réseau virtuel** : nous avons configuré deux bridges réseaux virtuels (vmbr1 et vmbr2) pour séparer le trafic réseau des deux premières vm.

### 3. Proxmox

Nous allons  nous connecter au gui et installer proxmox sur la vm 4311 de l hyperviseur 03 (nous sommes le groupe 31) via ce lien https://hyp-03.lssystem.be/ 
<img width="1719" alt="Capture d’écran 2024-10-24 à 12 36 04" src="https://github.com/user-attachments/assets/99a2e064-397c-47d4-bc31-663fb8a58575">
Nous allons ensuite installer proxmox via le gui:

<img width="1416" alt="Capture d’écran 2024-10-24 à 12 52 37" src="https://github.com/user-attachments/assets/8e2ac21e-62ee-4fa9-8c3e-043137cbf3e4">

<img width="1414" alt="Capture d’écran 2024-10-24 à 12 53 25" src="https://github.com/user-attachments/assets/9214e86f-906a-4fd2-96b6-2a8127dc460b">

<img width="1419" alt="Capture d’écran 2024-10-24 à 12 53 51" src="https://github.com/user-attachments/assets/f07b3ff6-41fa-482e-8573-4151b0ec8e49">

<img width="1421" alt="Capture d’écran 2024-10-24 à 12 54 28" src="https://github.com/user-attachments/assets/3176bf19-c3be-4247-9254-766146ca6696">
<img width="1406" alt="Capture d’écran 2024-10-24 à 13 32 43" src="https://github.com/user-attachments/assets/69fe91c1-e35e-436e-a1c9-418b3aefb4b4">



<img width="1414" alt="Capture d’écran 2024-10-24 à 13 05 40" src="https://github.com/user-attachments/assets/b4430f47-2b73-4ef1-9f11-34074c18037d">

La machine de la VM du routeur contient 3 interfaces réseaux. L'interface linux bridge vmbr0 connecté à une interface réseau physique qui a une adresse IP qui est directement connecté à internet, et les 2 interfaces linux bridge vmbr1 et vmbr2 ne sont pas connectés à aucune interface réseau physique. Ces 2 bridge seront utilisés par le client 1 et le client 2 respectivement pour pouvoir communiquer entre eux en passant par le routeur.

![Capture](https://github.com/user-attachments/assets/deeafaa0-b2dd-4282-ac17-18f8616c8d93)

Voici la configuration réseau de la VM routeur dans le fichier /etc/network/interfaces.
On voit son adresse IP WAN 172.16.0.131 qui lui permet de communiquer avec internet ainsi que les 2 adresses IP 10.0.2.131 et 10.0.1.131 qui sont les IP des interfaces vmbr2 et vmbr1.

![Capture d’écran 2024-10-24 123153](https://github.com/user-attachments/assets/9fec7a9f-ba82-4a3a-89ef-ea37e2705e47)

Pour que la machine routeur puisse fonctionner, il a fallu décommenter la ligne "net.ipv4.ip_forward=1" dans le fichier /etc/sysctl.conf. Cela permet à ce router d'activer l'IP forwarding sur Linux.

![Capture d’écran 2024-10-24 123657](https://github.com/user-attachments/assets/8b219703-3eeb-4a0a-8a79-8f4f78ba7dc6)


### 4 connexion rdp et à l'interface graphique

Nous allons maintenant nous connecter en rdp a la machine via l'adresse mise dans le pdf du laboratoire, Ensuite, nous accédons à distance au jump server de l’hyperviseur n°3. Une fois connectés via RDP, nous accédons à l'interface graphique de Proxmox en ouvrant un navigateur et en entrant l'adresse suivante : https://172.16.0.32 , correspondant à l'IP de l'hyperviseur Proxmox pour notre groupe.


### 5 Ajout des Linux Bridges et du volume zfs
Connectés à Proxmox, nous avons ensuite configuré deux ponts réseau supplémentaires, appelés Linux Bridges, en gardant les paramètres par défaut pour chacun. Ces ponts, vmbr1 et vmbr2, sont nécessaires pour assurer la communication entre les futures machines virtuelles que nous allions déployer. Cette étape impliquait l'ajout des ponts dans l’onglet réseau de l’hyperviseur et l'application des changements pour garantir leur bonne configuration.
Dans le but de configurer un espace de stockage nous avons mis en place un volume ZFS en RAID 1. Cette configuration utilise deux disques en miroir, garantissant ainsi la sécurité des données en cas de défaillance de l’un des disques. Nous avons accédé à l’onglet de gestion des disques de Proxmox, puis spécifié que le volume serait configuré en RAID 1 en utilisant les deux disques disponibles. Ce volume servira de stockage principal pour les futures machines virtuelles.

### 6 Création des machines virtuelles

Nous avons créé trois machines virtuelles (VM) dans Proxmox, chacune ayant des connexions réseau distinctes. VM0, configurée comme routeur, est reliée aux trois ponts vmbr0, vmbr1 et vmbr2. Ce rôle de routeur permettra à VM0 de fournir un accès à internet aux deux autres machines, VM1 et VM2, qui, elles, sont reliées respectivement aux ponts vmbr1 et vmbr2. Nous avons ajouté des interfaces réseau à VM0 pour faciliter cette connectivité étendue. Cela nous permettra d’établir une passerelle internet unique pour l’ensemble du réseau.


### 7 adressage ip

Pour VM0, nous avons assigné l’adresse IP 172.16.0.132 sur l'interface connectée au bridge vmbr0, avec une gateway en 172.16.0.1. En configurant uniquement cette interface, nous nous assurons que la machine aura accès à internet et qu'il n'y aura pas de conflits potentiels avec les autres interfaces lors des futures configurations. Par la suite, nous avons également ajouté des configurations IP pour les interfaces reliées à vmbr1 et vmbr2, afin de garantir la connectivité entre VM1 et VM2.

Voici la configuration du client 2. La logique pour le client 1 est la même. Il a fallu lui attacher le linux bridge vmbr0, car le processus d'installation de debian nécessite une connexion à internet pour installer les paquets. Ensuite, il faut enlever cette interface réseau pour n'utiliser que celui qui lui est dédié (vmbr2 dans le cas de la VM client 2)

![Capture d’écran 2024-10-24 133252](https://github.com/user-attachments/assets/f0e03e71-a2c2-433a-b788-e41a6d49a237)


### 8 ping

![379852161-cdc03252-fbed-4500-ac41-fceb05a015aa](https://github.com/user-attachments/assets/a01cb448-bd0e-4a8e-890d-67ea3541d4ea)
