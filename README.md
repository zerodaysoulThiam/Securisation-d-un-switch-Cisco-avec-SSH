# 🚀 Projet CCNA2 – Configuration et sécurisation d’un switch Cisco avec SSH

![CCNA Badge](https://img.shields.io/badge/Certification-CCNA-blue?style=for-the-badge)
![Packet Tracer](https://img.shields.io/badge/Tool-Packet_Tracer-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 🎯 Objectif du projet
Sécuriser un switch Cisco et configurer l’accès distant via SSH, avec :

- VLAN/IP  
- Mots de passe enable et console  
- Cryptage des mots de passe  
- Création d’utilisateur local  
- Configuration VTY pour SSH uniquement  
- Génération de clé RSA  
- Test de connexion SSH depuis un PC

---

## 💻 Configuration réseau
| Appareil | Interface | IP Address | Subnet Mask |
|----------|-----------|-----------|-------------|
| SW1 | VLAN 1 | 10.10.10.2 | 255.255.255.0 |
| PC1 | Carte réseau | 10.10.10.10 | 255.255.255.0 |

---

## ⚡ Commandes principales
```bash
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! VLAN/IP
SW1(config)# interface vlan 1
SW1(config-if)# ip address 10.10.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Mots de passe et sécurité
SW1(config)# enable secret cisco
SW1(config)# line console 0
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config)# service password-encryption

! SSH
SW1(config)# ip domain-name matar.com
SW1(config)# crypto key generate rsa
SW1(config)# username admin password cisco
SW1(config)# line vty 0 4
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# exit

! Sauvegarde
SW1# copy running-config startup-config
SW1# show ip ssh

### 🔗 Liens et contacts

🌐 Site personnel : engineermokhtar.tech

✉️ Email : mokhtar.thiam@securitenumerique-sn.com

📂 Fichier Packet Tracer : SW1.pkt (à inclure dans le repo)
