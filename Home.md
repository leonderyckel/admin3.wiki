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
Nous allons ensuite installer proxmox via le gui et mettre les informations suivantes au niveau de l ip : <br>
Management Interface : enp6s18 <br>
Hostname (FQDN) : hyp-stu-311.ephec.lab <br>
IP Address: 172.16.0.31/24 <br>
Gateway : 172.16.0.1 <br>
DNS Server : 1.1.1.1
### 





