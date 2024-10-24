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


![Capture](https://github.com/user-attachments/assets/deeafaa0-b2dd-4282-ac17-18f8616c8d93)

![Capture d’écran 2024-10-24 123153](https://github.com/user-attachments/assets/9fec7a9f-ba82-4a3a-89ef-ea37e2705e47)
![Capture d’écran 2024-10-24 123657](https://github.com/user-attachments/assets/8b219703-3eeb-4a0a-8a79-8f4f78ba7dc6)
![Capture d’écran 2024-10-24 133252](https://github.com/user-attachments/assets/f0e03e71-a2c2-433a-b788-e41a6d49a237)

### 4 connexion rdp



