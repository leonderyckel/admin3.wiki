Auteurs : Basile Huwart, Thibault Delime, Léon de Ryckel

# LABO 3
## Avant de commencer
Avant de réaliser le labo 3, il faut faire de l'espace pour l'ISO des machines Windows Server 2022, nous avons donc vidé les disques des autres ISO que nous avions installés. (ici le disque VMs)
Nous avons aussi supprimé les autres VM pour faire de la place pour les 2 VM Windows Server 2022 que nous allons lancer. Nous avons juste gardé le router Pfsense pour le routage. (ici le disque VirtualMachines)

![Capture d’écran 2024-11-12 140956](https://github.com/user-attachments/assets/41bd2f0c-91a8-4e3c-a71e-bc893baebf4e)

Nous allons aussi détruire les disques ZFS et les remplacer par un disque de type directory sur lequel l'ISO Windows Server.

![Capture d’écran 2024-11-12 141817](https://github.com/user-attachments/assets/82577bdb-c9d0-459b-b705-ae4e4b48fb53)


Ici, nous créons un disque directory 

![Capture d’écran 2024-11-12 142206](https://github.com/user-attachments/assets/9ca8057a-9b30-417c-a952-f88deab086af)

Nous l'appelons D312 pour le node hyp-stu-312, nous faisons la même chose pour hyp-stu-311 avec la créations du disque D311
![Capture d’écran 2024-11-12 142236](https://github.com/user-attachments/assets/08851209-ee20-461a-92f3-d20b2b8d32bb)
Nous sélectionnons les 2 nodes pour qu'ils puissent chacun accéder aux ressources du disque. Nous donnons le type ISO à content, car ce disque stockera des ISO

## Installation des ISO

![Capture d’écran 2024-11-12 142437](https://github.com/user-attachments/assets/4122ef06-130d-4a23-8401-6a7636bb3331)

Ici nous allons stocker les ISO nécessaire aux VM Windows Server 2022, ils sont stockés dans le disque D311. Il y a 2 ISO, l'ISO principal de l'OS Windows Server 2022 et un ISO VirtIO pour faire fonctionner la connexion réseau. Il faut aussi bien sélectionner Windows dans le Guest OS et la version 2022. 


![Capture d’écran 2024-11-14 172624](https://github.com/user-attachments/assets/b6b883ea-9f8f-4bee-b973-8675c95a3610)

## Configuration de la machine

Ensuite, nous lançons la VM, nous finissons la configuration de base et donnons un mot de passe. Un fois que cela est fait nous nous retrouvons sur le bureau Windows, il faut aller dans le disque D qui est le disque VirtIO et démarrer le programme "virtio-win-guest-tools". Cela va permettre à faire fonctionner la connexion réseau.

![Capture d’écran 2024-11-14 180004](https://github.com/user-attachments/assets/74fb47e6-c9dc-4db5-a5cc-4f4fc986e4cb)

Il faut donner une adresse IP à la machine, ici nous sommes sur la machine qui fera office de DC

![Capture d’écran 2024-11-19 163320](https://github.com/user-attachments/assets/7209bb28-8c32-4c56-b20c-c21b845d98e9)

Pour commencer à configurer le DC, il faut se rendre sur le programme "Gestionnaire de Serveur"

![Capture d’écran 2024-11-19 163104](https://github.com/user-attachments/assets/5d29a001-7582-4d12-948a-1e65ae81371c)

Nous changeons le fuseau horaire pour que notre machine soit à l'heure.

![Capture d’écran 2024-11-19 163420](https://github.com/user-attachments/assets/97c68737-8044-415a-9a0a-9f11bf90fc73)

Nous allons ensuite donner un nom à notre machine, pour se faire, il faut cliquer sur l'option nom d'ordinateur.

![Capture d’écran 2024-11-19 165337](https://github.com/user-attachments/assets/e0e4ec55-81f9-4bbe-bc9e-5a8a8c3b41e7)

Nous lui donnons un nom cohérent, ici ça sera "DC-Server"


![Capture d’écran 2024-11-19 165544](https://github.com/user-attachments/assets/966aae9c-d6bd-4e12-b4ab-abe956871ef7)

Nous allons ensuite attribuer à ce serveur les rôle qu'il doit avoir, il faut qu'il soit un dhcp, dns, ad dc et files server.

![Capture d’écran 2024-11-19 170119](https://github.com/user-attachments/assets/a40fab39-d200-49ff-a2b5-a8f512dc9470)

dans les fonctionnalités, nous sélectionnons seulement "gestion de stratégie de groupe" en plus de celles par défaut.

![Capture d’écran 2024-11-19 170218](https://github.com/user-attachments/assets/08c4a35e-1acc-4fd6-a733-e83f0731e3fc)

Sur les autres onglets, nous pouvons garder la configuration par défaut et nous acceptons les modifications.


![Capture d’écran 2024-11-19 170303](https://github.com/user-attachments/assets/8ae15b08-2427-43de-b63b-c7f36b1d0ec3)

Ensuite, nous allons créer une nouvelle forêt dons le domaine-racine sera "stu31.lab"

![Capture d’écran 2024-11-19 170707](https://github.com/user-attachments/assets/c033d0e3-262a-46be-90eb-c36883bb9c96)


Nous cochons l'option DNS et nous donnons un mot de passe à notre domaine-racine

![Capture d’écran 2024-11-19 170801](https://github.com/user-attachments/assets/9e529b8b-f8ae-40b4-8b30-5bd8204cec61)

Nous gardons le reste des paramètres par défauts et nous finissons l'installation.

![Capture d’écran 2024-11-19 171033](https://github.com/user-attachments/assets/f41fcd3a-7864-401d-a2d9-807437a11455)

Il y a un redémarrage. On voit que le nom de l'utilisateur administrateur a changé.

![Capture d’écran 2024-11-19 171444](https://github.com/user-attachments/assets/97081190-d11d-4850-aa70-4751ac77cc4a)

Nous allons ensuite créer des nouvelles OU dans notre AD, ces OU seront "ordinateurs", "utilisateurs" et "groupes"

![Capture d’écran 2024-11-19 171903](https://github.com/user-attachments/assets/1509b50b-b2d2-440a-83ab-ccbc8ae11d69)

Ici nous créons l'OU utilisateurs, nous faisons aussi "ordinateurs" et "groupes" par la suite.

![Capture d’écran 2024-11-19 171956](https://github.com/user-attachments/assets/f4f6d7f6-740c-45c9-aafb-1711cb83cbc4)



Nous commençons par créer un nouvel utilisateur.


![Capture d’écran 2024-11-19 172132](https://github.com/user-attachments/assets/5f226be8-dc4f-4e59-b4d2-7eb34879a1f6)

Ensuite, nous créons un nouveau groupe que nous allons appeler "étudiants".


![Capture d’écran 2024-11-19 172439](https://github.com/user-attachments/assets/bee86606-eeaa-4b9f-8bb1-3eb08d4d8107)


Nous allons ajouter l'étudiant créé dans le groupe étudiant 


![Capture d’écran 2024-11-19 172526](https://github.com/user-attachments/assets/64482d79-1c62-48e5-8534-78b877a90be0)

Une fois cela terminé, nous lançons l'autre VM Windows Server 2022 qui sera la machine cliente. Nous faisons les mêmes installations et configuration de base pour y permettre d'utiliser la connexion réseau. Cette fois-ci, nous lui donnons l'adresse IP du DC comme DNS.

![Capture d’écran 2024-11-19 172853](https://github.com/user-attachments/assets/f7d73396-61ea-425a-8f93-b2756029b08d)


Nous allons sur le Gestionnaire de Server et nous mettons notre machine client dans le même domaine que notre DC

![Capture d’écran 2024-11-19 173109](https://github.com/user-attachments/assets/c8a6cbdc-1e86-4d55-8cf6-9d85d1f55d4f)

Il faut donner le login/mot de passe d'un utilisateur existant pour pouvoir ajouter notre machine cliente dans le domaine.

![Capture d’écran 2024-11-19 173150](https://github.com/user-attachments/assets/4939a823-f4f3-4c22-b278-0beb1e3e0eb8)

Nous retournons sur notre DC et dans l'AD, nous transférons la machine cliente qui est apparue dans l'OU Computers vers notre OU ordinateurs que nous avions créés précédemment.

![Capture d’écran 2024-11-19 173326](https://github.com/user-attachments/assets/8fa090a3-c944-4e39-a084-0bcae13c96ec)

Nous nous rendons maintenant dans le manager des GPO.

![Capture d’écran 2024-11-19 173502](https://github.com/user-attachments/assets/03868719-76ec-4e06-8471-09fca78ae331)

Nous créons une nouvelle GPO que nous appelons "StudentGPO". Cette GPO s'appliquera sur le groupe "étudiant" que nous avions créé plus tôt

![Capture d’écran 2024-11-19 180417](https://github.com/user-attachments/assets/18aae381-9394-459a-8aa7-507fbdbca5a0)


Dans le manager de GPO, nous activons le NTP dont les règles se trouvent dans le fichier Fournisseurs de temps

![Capture d’écran 2024-11-19 174614](https://github.com/user-attachments/assets/632092e8-805b-44c5-9fdc-d34e074d9397)

Il faut cocher la case "activé", ce sera la même chose pour toutes les prochaines règles à activer.

![Capture d’écran 2024-11-19 174709](https://github.com/user-attachments/assets/c5b44a6d-3d02-42e9-86d8-ee52760eebb6)

Ensuite, nous activons la règle de complexité des mots de passes.

![Capture d’écran 2024-11-19 175206](https://github.com/user-attachments/assets/81efe08c-5afb-4dda-9411-55c825733ba8)

Enfin, nous activons la connexion en RDP.

![Capture d’écran 2024-11-19 180115](https://github.com/user-attachments/assets/c6458c18-2871-408e-b767-df5da8e59c62)

## Questions 

Que signifie l’acronyme “FSMO” dans le cadre de ce cours ?
FSMO, pour Flexible Single Master Operation, est un modèle d'Active Directory qui définit des rôles essentiels pour garantir le bon fonctionnement du domaine, notamment en assurant l'authentification et les autorisations des utilisateurs sans interruption.

Les rôles FSMO sont les suivants :

RID Master
PDC Emulator
Domain Naming Master
Infrastructure Master

Qu’est-ce qu’une GPO et à quoi sert-elle ?
Une GPO (Group Policy Object) est un ensemble de paramètres configurés pour un groupe d’utilisateurs ou d’ordinateurs auquel elle est appliquée.

Elle permet :d’attribuer des rôles spécifiques (ex. : synchronisation NTP, autorisation de connexion RDP),
de définir des règles obligatoires comme la complexité minimale requise pour les mots de passe des utilisateurs.

Quelle est la différence entre un Security Group et un Distribution Group dans les User Groups ? Quels sont les scopes possibles d’un Security Group et à quoi correspondent-ils ?

Security Group : permet d’attribuer des permissions d’accès aux ressources partagées pour les membres du groupe.
Distribution Group : utilisé pour créer des listes de distribution d’e-mails.
Les scopes possibles pour un Security Group sont :
Domain Local : utilisable uniquement dans le domaine où il a été créé.
Global : utilisable uniquement dans l’Active Directory où il a été créé.
Universal : utilisable dans toute la forêt (forest) Active Directory.


