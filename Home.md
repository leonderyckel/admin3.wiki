Contributeurs: Basil Huwart, Thibault Delime, Léon de Ryckel

## Rapport Tp1 (fais le 22/10)

###  1. Introduction
Ce rapport détaille les étapes de réalisation du premier laboratoire qui consiste à installer l'hyperviseur Proxmox, à configurer un environnement réseau virtuel et à interconnecter plusieurs machines virtuelles. L'objectif final de ce laboratoire est que les 3 machines puissent communiquer entre elles via l'une d'elle qui sera le routeur.
Nous avons procédé à l'installation de Proxmox  à la création des vm, à la configuration du réseau via des bridges Linux, et à l'interconnexion de ces vm à travers une machine faisant office de routeur.

###  2. Description de l'infrastructure
L'infrastructure que nous avons mise en place se compose de :
* **Proxmox** : un hyperviseur de type 1 qui nous permet de gérer plusieurs machines virtuelles sur un même serveur physique.
* **Machines virtuelles** : trois VMs ont été créées, deux connectées à des réseaux virtuels distincts, et une jouant le rôle de routeur entre ces réseaux.
* **Réseau virtuel** : nous avons configuré deux bridges réseaux virtuels (vmbr1 et vmbr2) pour séparer le trafic réseau des deux premières vm.



