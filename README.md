# 🏛️ Projet SIO-Mairie : Condé en Normandie

![BTS SIO](https://img.shields.io/badge/Formation-BTS%20SIO%20SISR-2563eb?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2016-0078D6?style=flat-square&logo=windows)
![PowerShell](https://img.shields.io/badge/Automatisation-PowerShell-5391FE?style=flat-square&logo=powershell)
![Cisco](https://img.shields.io/badge/R%C3%A9seau-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco)
![License](https://img.shields.io/badge/Licence-MIT-16a34a?style=flat-square)

> **🌐 Version Web (GitHub Pages) :** [https://ayoubhry.github.io/sio-mairie-conde/](https://ayoubhry.github.io/sio-mairie-conde/)  
> **💼 Portfolio :** [https://ayoubhry.github.io/portfolio/](https://ayoubhry.github.io/portfolio/) · **📚 Documentation SISR :** [https://ayoubhry.github.io/docs/](https://ayoubhry.github.io/docs/)

---

## 🎯 Présentation simple du projet

Ce dépôt regroupe l'ensemble du travail réalisé dans le cadre du **BTS SIO option SISR** (Lycée Jean Rostand, Caen) pour concevoir et déployer le **système d'information d'une mairie fictive : Condé en Normandie**.

L'infrastructure couvre **14 services municipaux** et **63 postes de travail**, de la segmentation réseau jusqu'à la sécurisation d'un site web public en DMZ.

### Ce qui a été mis en place

| Note de service | Thème | Réalisation principale |
| :--- | :--- | :--- |
| **NS1** | Réseau & Annuaire AD | Plan d'adressage 14 VLANs (`/24`), charte de nommage, script PowerShell de création AD (OU, groupes, 63 utilisateurs/postes), DNS et 14 étendues DHCP. |
| **NS2** | Intranet (Packet Tracer) | Routage inter-VLAN sur commutateur Cisco 3560, relais DHCP (`ip helper-address`) et serveur web intranet `http://intranet.conde.local`. |
| **NS4** | Site Web Public en DMZ | Architecture 3 tiers en DMZ (`172.33.110.0/24`), répartition de charge sur 2 serveurs web (NAT rotary) et filtrage strict par ACL (`WAN-IN`, `LAN-IN`, `DMZ-IN`). |
| **NS5** | Stockage & Partages SMB | Script PowerShell créant les partages `Commun` et `Perso$` (63 dossiers, lecteur `H:`), droits NTFS fins, ABE, et étude haute disponibilité DFS. |

---

## 📁 Arborescence du dépôt

```text
sio-mairie-conde/
├── index.html             # Site vitrine / compte rendu interactif (GitHub Pages)
├── css/
│   └── style.css          # Charte graphique harmonisée avec le portfolio (clair/sombre)
├── js/
│   └── app.js             # Navigation par onglets, liens directs (#ns1, #ns4...), copie de code
├── scripts/               # Scripts PowerShell d'automatisation (NS1_Annuaire_AD.ps1, NS5_Stockage.ps1)
├── packet-tracer/         # Maquettes Cisco (.pkt) et fichiers de configuration CLI
├── captures/              # Captures d'écran de validation et de tests
├── LICENSE                # Licence MIT
└── README.md              # Présentation générale du dépôt
```

---

## 🛠️ Environnement technique

- **Serveur :** VM Windows Server 2016 sous VirtualBox (`Conde` — domaine `conde.local`, NetBIOS `ADCONDE`)
- **Interfaces réseau :**
  - `Ethernet` (réseau interne VLAN 40) : `172.33.99.10/24`
  - `Ethernet 2` (NAT, accès Internet) : `10.0.3.15`
- **Simulation réseau :** Cisco Packet Tracer (Switch L3 3560, routeur de bordure `R-CONDE`)
- **Automatisation :** PowerShell (Active Directory, DNS, DHCP, SMB/NTFS)

---

## 🎓 Compétences BTS SIO SISR mobilisées

- **B1.1** — Recensement des ressources numériques (63 postes, charte de nommage, intégration AD)
- **B1.3** — Mise en place des niveaux d'habilitation (groupes, droits NTFS, horaires d'accès, accès distant)
- **B1.4** — Continuité de service (répartition de charge DMZ, tests de panne, architecture DFS prévue)

---

## 👤 Auteur

**Ayoub Houraoui** — Étudiant en BTS SIO option SISR (Lycée Jean Rostand, Caen)  
[Portfolio](https://ayoubhry.github.io/portfolio/) · [LinkedIn](https://fr.linkedin.com/in/ayoub-houraoui) · [GitHub](https://github.com/ayoubhry)
