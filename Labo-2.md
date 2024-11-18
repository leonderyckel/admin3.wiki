# Labo 2

### 1. Introduction

Pour ce labo nous avons exploré les concepts de clustering et de SAN. L'objectif principal était de mettre en place un cluster de deux hyperviseurs Proxmox et d’implémenter un SAN pour le stockage partagé. Ce laboratoire permet d’acquérir des compétences pratiques dans la gestion d’infrastructures virtuelles complexes, avec des applications concrètes en répartition de charge, haute disponibilité, et scalabilité.

### 2. Préparatifs

2.1 Configuration des hyperviseurs Proxmox

Deux machines virtuelles Debian ont été préparées à l’avance. L’installation de Proxmox a été réalisée sur ces machines, en s’assurant que les interfaces réseau et les configurations de base soient conformes aux exigences. Les configurations des interfaces incluent l'attribution d'adresses IP statiques, ainsi que la connexion aux réseaux de gestion et de stockage.

2.2 Configuration réseau

Pour chaque hyperviseur, nous avons créé un tableau récapitulatif listant les interfaces réseau, leurs adresses MAC, leurs dénominations Linux et leurs associations avec les ponts Proxmox. Cela permet une gestion structurée des interfaces et évite toute confusion lors de la configuration des ponts réseau.


Nom du pont | Adresse MAC | Interface Linux | Rôle
-- | -- | -- | --
vmbr0 | XX:XX | enp0s3 | Management
vmbr1 | XX:XX | enp0s8 | SAN
vmbr2 | XX:XX | enp0s9 | Migration




