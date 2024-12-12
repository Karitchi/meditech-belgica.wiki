# Rapport de Projet de Sécurité des Réseaux

## Membres du Groupe

- Nicolas Biermez
- Alexis Jacobs
- Louis Abraham
- Noel Yando Fotso Junior

## Introduction

Ce rapport présente la simulation d’une infrastructure réseau sécurisée pour la Maison Médicale MediTech Belgica, réalisée sous GNS3. L’objectif principal était de concevoir un réseau offrant un maximum de sécurité tout en répondant aux besoins fonctionnels de l’établissement. Nous détaillons ici la topologie réseau, les services configurés, les mécanismes de sécurité déployés, ainsi que les résultats obtenus.

## Plans

- **Topologie Idéale**  
  <https://github.com/Karitchi/meditech-belgica/blob/main/topologie%20id%C3%A9ale/topologie-id%C3%A9ale.png>
- **Topologie Actuelle**  
  <https://github.com/Karitchi/meditech-belgica/blob/main/topologie%20actuelle/topologie-actuelle.png>
- **Les Différents Clients**
  - 3 Doctors
  - 2 Secretaries
  - 1 Bastion
  - 3 Guests
  - 1 External
- **Les Différents Services**

  - **Windows Server :**
    - Active Directory
    - DNS
    - DHCP
  - **Serveur Debian Interne :**
    - Serveur Web Apache
  - **Serveur Debian Externe :**
    - Serveur Web Apache

- **Les Différents VLANs et Subnets**

  | Nom            | Numéro | Subnet    | Masque |
  | -------------- | ------ | --------- | ------ |
  | Doctor         | 10     | 10.10.0.0 | /24    |
  | Secretary      | 20     | 10.20.0.0 | /24    |
  | Windows_Server | 30     | 10.30.0.0 | /24    |
  | Server         | 40     | 10.40.0.0 | /24    |
  | Management     | 50     | 10.50.0.0 | /24    |
  | DMZ            | 60     | 10.60.0.0 | /24    |
  | Guest          | 70     | 10.70.0.0 | /24    |

## Configurations

### GNS3

- Le projet a été réalisé sur un serveur GNS3 distant, accessible grâce à une connexion VPN (WireGuard).

### Clients

- **Machine Doctor**
  - IP : DHCP (Windows Server)
  - IP : DNS (Windows Server)
- **Machine Secretary**
  - IP : DHCP (Windows Server)
  - IP : DNS (Windows Server)
- **Machine Guest**
  - IP : DHCP (PfSense-2)

### Serveurs

- **Serveur Interne**
  - IP : 10.40.0.2
  - Apache installé
- **Serveur Externe**
  - IP : 10.60.0.2
  - Apache installé

### Points Clés de Sécurité de notre **Serveur Windows**

### 1. Réseau

- **Isolation VLAN** : Serveur placé dans le VLAN 30 dédié à l'Active Directory.
- **IP Fixe** : `10.30.0.11`
- **DNS interne** : Résolution DNS limitée au serveur pour éviter les interférences externes.

### 2. Active Directory Domain Services

- **Promotion en contrôleur de domaine** : Centralisation des identités et des droits.

### 3. DHCP

- **Pools VLAN spécifiques** : Attribution restreinte des IP par VLAN.
- **DNS et Gateway précis** : Référencement du serveur comme DNS et d'une passerelle contrôlée.

![image](https://github.com/user-attachments/assets/6e5a95c7-b3a8-4d9d-a605-6d400981d293)

### 4. Service DNS

- **A Records**
- **Protection contre le cache poisoning** : Résolution interne uniquement.

![image](https://github.com/user-attachments/assets/cd242bb8-c9af-477a-b9d0-60b02fd964c1)

---

### Network Devices

- **PfSense-1**  
  <https://github.com/Karitchi/meditech-belgica/tree/main/pfsense/pfsense-1>
- **PfSense-2**  
  <https://github.com/Karitchi/meditech-belgica/tree/main/pfsense/pfsense-2>
- **switch**:

#### 1. Sécurisation de l'accès SSH
Notre code complet (switch L2) se trouve ici: [![Voir le code](https://img.shields.io/badge/Voir-le_code-blue)](https://github.com/Karitchi/meditech-belgica/blob/main/switch/l2-1.txt)

- **Version SSH** : Configuration de SSH version 2.

- **Liste d'accès (ACL)** : Nous utilisons une access-list pour restreindre les connexions SSH à une plage IP spécifique (`10.50.0.0/24`). Toutes les autres tentatives seront rejetées et retenue dans le buffer dédier au log de plus seul les clients connaissant le mots de passe serons ce connecter (idéalement le password dois être protéger avec enable secret pour un hachage de type MD5).

- **Timeout des sessions inactives** : Un délai d'inactivité de 15 minutes est configuré pour éviter les sessions inutilisées.

- **Accès exclusif** : Seul SSH est autorisé sur les lignes VTY.


##### Commandes exemple (de notre configuration)

```sh
ip domain-name meditechbelgica.be
ip ssh version 2
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr

access-list 50 permit 10.50.0.0 0.0.0.255
access-list 50 deny any log

line vty 0 4
access-class 50 in
exec-timeout 15 0
transport input ssh
```

#### 2.Protection contre les attaques réseau

- DHCP Snooping : sécurité sur les VLANs 10 et 20 pour bloquer les serveurs DHCP malveillants .

- Inspection ARP : Activée sur les VLANs 10 et 20 pour empêcher les attaques ARP (spoofing).

- Interfaces fiables : Les interfaces en mode trunk sont signaler comme fiables pour DHCP et ARP ce trafique nous paraissant légitime.

##### Commandes exemple (de notre configuration)

```sh
ip arp inspection vlan 10,20
ip dhcp snooping vlan 10-20
ip dhcp snooping
```

#### 3.Sécurité des interfaces

- Segmentation réseau : Les interfaces sont associées aux différents VLANs pour séparer les groupes d'utilisateurs.

- Port Security : Pour les interfaces en mode access avec les paramètres suivants :
  Violation : En cas de détection d'une adresse MAC non autorisée, le port passe en mode restrict.

- Sticky MAC : Les adresses MAC apprises dynamiquement sont automatiquement ajoutées à la configuration.

##### Commandes exemple (de notre configuration)

```sh
interface GigabitEthernet1/0
 switchport access vlan 10
 switchport mode access
 switchport port-security violation restrict
 switchport port-security mac-address sticky

```

#### 4.Gestion des accès et des utilisateurs

- Authentification des utilisateurs
- interface vlan 50 (avec ip dans ce vlan) pour l'administrateur réseau , accessible depuis bastion

##### Commandes exemple (de notre configuration)

```sh
enable secret xxx
username yyy privilege 15 secret xxx

interface Vlan50
 ip address 10.50.0.201 255.255.255.0
```

## Conclusion

Ce projet a permis de sécuriser le réseau de la Maison Médicale MediTech Belgica en mettant l’accent sur la configuration des switches Cisco L2 et des pare-feux PfSense. La sécurisation des switches a été réalisée à travers des mesures telles que le contrôle des accès SSH, la protection contre les attaques DHCP et ARP, ainsi que la sécurité des ports pour éviter les intrusions. Les pare-feux PfSense ont assuré un filtrage strict du trafic entrant et sortant, offrant ainsi un contrôle renforcé des accès externes. En combinant ces éléments, nous avons pu construire un réseau sécurisé et adapté aux besoins de l’établissement.

Certaines améliorations auraient pu être apportées, un switch l3 auraient pu être utilisé pour obtenir un réseau tier 2 au niveau des serveurs internes, les règles de firewall de la dmz auraient pu être un peu moins restrictives, pour permettre au serveur web d'avoir accès à internet, il nous a été également signaler que switchport port-security mac-address sticky, suffit à sécuriser physiquement le port en limitant à un seul appareil et en verrouillant sa MAC address. Dans ce cas, activer DAI peut sembler redondant, car l'accès non autorisé est déjà bloqué dès la couche 2.

## Distribution des tâches

Nicolas Biermez :

- Conception de l'architecture réseau globale
- Configuration du serveur GNS3 distant pour la mise en œuvre du projet
- Configuration des machines clients pour les différents utilisateurs de l'infrastructure
- Configuration principale de pfSense
- Configuration du serveur web externe
- Configuration du serveur interne
- Rédaction du wiki lié au projet
- Correction de bugs

Alexis Jacobs :

- Conception de l'architecture réseau globale
- Configuration secondaire de pfSense
- Configuration principale du matériel Cisco et de sa sécurité
- Configuration secondaire d'Active Directory
- Configuration principale des services Windows Server
- Rédaction du wiki lié au projet
- Correction de bugs

Louis Abraham :

- Conception de l'architecture réseau globale
- Correction de bugs
- Rédaction du wiki lié au projet
- Configuration secondaire du matériel Cisco

Noel Yando Fotso Junior :

- Conception de l'architecture réseau globale
- Correction de bugs
- Rédaction du wiki lié au projet
- Configuration secondaire du matériel Cisco
- Configuration principale des services Windows Server
- Installation et configuration de base de Windows Server
- Assistance pour la mise en place de l'environnement de travail GNS3
