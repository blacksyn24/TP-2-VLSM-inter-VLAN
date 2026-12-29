# 🏢 TP 2 — Campus de 3 bâtiments : VLSM et routage inter-VLAN

![Cisco](https://img.shields.io/badge/Cisco-CCNA%20200--301-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Niveau-Interm%C3%A9diaire-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-VLSM%20%2F%20Inter--VLAN%20%2F%20SSH-purple?style=for-the-badge)

> Un bloc d'adresses découpé en VLSM, 9 sous-réseaux, 3 bâtiments reliés par un seul routeur
> en router-on-a-stick, et une administration en SSH.

---

## 📋 Description

Deuxième TP de ma série de révision **CCNA 1 + CCNA 2**, réalisé sous Cisco Packet Tracer
pour préparer le **CCNA 200-301**. Il simule un campus de trois bâtiments (administration,
commercial, technique et serveurs). Chaque bâtiment a son propre réseau de couche 2 et se
connecte à **R1** par un trunk 802.1Q. R1 assure le routage entre tous les VLAN.

Le TP combine **9 notions** dans un seul réseau de **21 équipements** :
configuration de base, SSH v2, calcul de sous-réseaux, **VLSM**, VLAN, trunks 802.1Q,
VLAN natif 99, router-on-a-stick et VLAN de gestion.

---

## 🗺️ Topologie

<p align="center">
  <img width="2200" height="1590" alt="TP2_Topologie" src="https://github.com/user-attachments/assets/6afcf65c-1e23-424f-b13f-7bf7767e3c28" />
</p>

<p align="center"><em>Schéma de la topologie du TP 2 (3 bâtiments reliés par R1)</em></p>

### 🧩 Zones du réseau

| Zone | Équipements | Rôle |
|---|---|---|
| 🔀 Routeur central | R1 | Router-on-a-stick sur 3 trunks, 9 sous-interfaces |
| 🏢 Bâtiment A (administration) | SW1, SW2, SW3, PC1 à PC4, PC-Admin | VLAN 10, 20, 99 |
| 🏬 Bâtiment B (commercial) | SW4, SW5, PC5 à PC8 | VLAN 30, 40, 99 |
| 🗄️ Bâtiment C (technique et serveurs) | SW6, SW7, PC9, PC10, Server-Web, Server-Fichiers | VLAN 50, 60, 99 |

### 🔌 Plan de câblage

| De | Port | Vers | Port | Type de lien | VLAN |
|---|---|---|---|---|---|
| R1 | Gi0/0 | SW1 | Gi0/1 | Trunk 802.1Q | 10, 20, 99 |
| R1 | Gi0/1 | SW4 | Gi0/1 | Trunk 802.1Q | 30, 40, 99 |
| R1 | Gi0/2 | SW6 | Gi0/1 | Trunk 802.1Q | 50, 60, 99 |
| SW1 | Fa0/1 | SW2 | Gi0/1 | Trunk 802.1Q | 10, 20, 99 |
| SW1 | Fa0/2 | SW3 | Gi0/1 | Trunk 802.1Q | 10, 20, 99 |
| SW1 | Fa0/10 | PC-Admin | NIC | Accès | VLAN 99 |
| SW2 | Fa0/1, Fa0/2 | PC1, PC2 | NIC | Accès | VLAN 10, 20 |
| SW3 | Fa0/1, Fa0/2 | PC3, PC4 | NIC | Accès | VLAN 10, 20 |
| SW4 | Fa0/1 | SW5 | Gi0/1 | Trunk 802.1Q | 30, 40, 99 |
| SW4 | Fa0/2, Fa0/3 | PC7, PC8 | NIC | Accès | VLAN 30, 40 |
| SW5 | Fa0/1, Fa0/2 | PC5, PC6 | NIC | Accès | VLAN 30, 40 |
| SW6 | Fa0/1 | SW7 | Gi0/1 | Trunk 802.1Q | 50, 60, 99 |
| SW6 | Fa0/2, Fa0/3 | Server-Web, PC9 | NIC | Accès | VLAN 50, 60 |
| SW7 | Fa0/1, Fa0/2 | Server-Fichiers, PC10 | NIC | Accès | VLAN 50, 60 |

### 🏷️ Légende

| Symbole | Signification |
|---|---|
| Trait plein | Lien simple (câble droit) |
| Cadres gris | Un bâtiment = un réseau de couche 2 séparé |
| Couleur d'un VLAN | Voir la légende de l'image (10 à 60, 99 en rouge) |
| VLAN 99 | Gestion et VLAN natif, un sous-réseau par bâtiment |

---

## 📖 Scénario

Une entreprise occupe un campus de 3 bâtiments. Chaque bâtiment a ses services et son propre
réseau local, sans lien direct avec les autres. Un seul routeur, **R1**, les relie par trois
trunks et assure le routage entre tous les VLAN. L'adressage est découpé en **VLSM** dans un
seul bloc **172.16.0.0/23**, pour ne gaspiller aucune adresse. L'administrateur gère tous les
switchs en SSH depuis PC-Admin, y compris ceux des autres bâtiments.

### 🎯 Objectifs
- ✅ Calculer un plan d'adressage **VLSM** à partir des besoins de chaque VLAN
- ✅ Créer les **VLAN** et les trunks 802.1Q (VLAN natif 99, `nonegotiate`, VLAN autorisés)
- ✅ Router entre les VLAN avec **router-on-a-stick** (9 sous-interfaces sur 3 ports)
- ✅ Créer un **VLAN de gestion** par bâtiment, avec passerelle par défaut sur les switchs
- ✅ Administrer les switchs à distance avec **SSH v2**
- ✅ Parquer les ports inutilisés dans le VLAN 999 et les éteindre

---

## 🖥️ Équipements

| Équipement | Nom | Rôle |
|---|---|---|
| 🔀 Routeur | R1 | Router-on-a-stick pour les 3 bâtiments |
| 🔁 Switch | SW1 | Bâtiment A, distribution |
| 🔁 Switch | SW2, SW3 | Bâtiment A, accès |
| 🔁 Switch | SW4 | Bâtiment B, distribution |
| 🔁 Switch | SW5 | Bâtiment B, accès |
| 🔁 Switch | SW6 | Bâtiment C, distribution |
| 🔁 Switch | SW7 | Bâtiment C, accès |
| 💻 PC / Serveurs | PC1 à PC10, PC-Admin, Server-Web, Server-Fichiers | Postes et serveurs |

---

## 📊 Plan d'adressage (VLSM)

Bloc de départ : **172.16.0.0/23**. Méthode : trier les besoins du plus grand au plus petit,
prendre la plus petite puissance de 2 telle que 2ⁿ − 2 ≥ adresses à prévoir (passerelle incluse),
puis placer les sous-réseaux l'un après l'autre.

| VLAN | Nom | Bât. | Besoin | Réseau | Masque | Passerelle (R1) | Plage utilisable | Broadcast |
|---|---|---|---|---|---|---|---|---|
| 10 | DIRECTION | A | 100 postes | 172.16.0.0/25 | 255.255.255.128 | 172.16.0.1 | .1 à .126 | 172.16.0.127 |
| 30 | VENTES | B | 60 postes | 172.16.0.128/26 | 255.255.255.192 | 172.16.0.129 | .129 à .190 | 172.16.0.191 |
| 20 | COMPTA | A | 50 postes | 172.16.0.192/26 | 255.255.255.192 | 172.16.0.193 | .193 à .254 | 172.16.0.255 |
| 40 | MARKETING | B | 28 postes | 172.16.1.0/27 | 255.255.255.224 | 172.16.1.1 | .1 à .30 | 172.16.1.31 |
| 50 | SERVEURS | C | 25 postes | 172.16.1.32/27 | 255.255.255.224 | 172.16.1.33 | .33 à .62 | 172.16.1.63 |
| 60 | TECH | C | 12 postes | 172.16.1.64/28 | 255.255.255.240 | 172.16.1.65 | .65 à .78 | 172.16.1.79 |
| 99 | GESTION A | A | 5 adresses | 172.16.1.80/29 | 255.255.255.248 | 172.16.1.81 | .81 à .86 | 172.16.1.87 |
| 99 | GESTION B | B | 3 adresses | 172.16.1.88/29 | 255.255.255.248 | 172.16.1.89 | .89 à .94 | 172.16.1.95 |
| 99 | GESTION C | C | 3 adresses | 172.16.1.96/29 | 255.255.255.248 | 172.16.1.97 | .97 à .102 | 172.16.1.103 |

Il reste libre tout ce qui est à partir de **172.16.1.104**.

| Poste | VLAN | Adresse IP | Passerelle |
|---|---|---|---|
| PC1 / PC3 | 10 | 172.16.0.11 / 172.16.0.12 (/25) | 172.16.0.1 |
| PC2 / PC4 | 20 | 172.16.0.194 / 172.16.0.195 (/26) | 172.16.0.193 |
| PC5 / PC7 | 30 | 172.16.0.130 / 172.16.0.131 (/26) | 172.16.0.129 |
| PC6 / PC8 | 40 | 172.16.1.2 / 172.16.1.3 (/27) | 172.16.1.1 |
| Server-Web / Server-Fichiers | 50 | 172.16.1.34 / 172.16.1.35 (/27) | 172.16.1.33 |
| PC9 / PC10 | 60 | 172.16.1.66 / 172.16.1.67 (/28) | 172.16.1.65 |
| PC-Admin | 99 | 172.16.1.85 (/29) | 172.16.1.81 |

| Switch | Adresse de gestion (VLAN 99) | Passerelle |
|---|---|---|
| SW1 / SW2 / SW3 | 172.16.1.82 / .83 / .84 (/29) | 172.16.1.81 |
| SW4 / SW5 | 172.16.1.90 / .91 (/29) | 172.16.1.89 |
| SW6 / SW7 | 172.16.1.98 / .99 (/29) | 172.16.1.97 |

---

## ⚙️ Configurations

Les fichiers complets sont dans le dossier [`configs/`](configs/) :
`R1.txt` et `SW1.txt` à `SW7.txt`.

<details>
<summary>🔧 Exemple : R1 (router-on-a-stick, bâtiment A, extrait)</summary>

```cisco
interface gigabitEthernet0/0
 description Trunk vers SW1 - Batiment A
 no shutdown

interface gigabitEthernet0/0.10
 description VLAN 10 DIRECTION
 encapsulation dot1Q 10
 ip address 172.16.0.1 255.255.255.128

interface gigabitEthernet0/0.20
 description VLAN 20 COMPTA
 encapsulation dot1Q 20
 ip address 172.16.0.193 255.255.255.192

interface gigabitEthernet0/0.99
 description VLAN 99 GESTION A
 encapsulation dot1Q 99 native
 ip address 172.16.1.81 255.255.255.248
```
</details>

> 🔐 Identifiants du TP : console `cisco`, enable secret `class`, SSH `admin` / `cisco123`
> (usage pédagogique uniquement).

---

## 🧪 Tests

| Test | Commande | Résultat attendu |
|---|---|---|
| Interfaces du routeur | `R1# show ip interface brief` | Gi0/0, Gi0/1, Gi0/2 et les 9 sous-interfaces en `up/up` |
| Table de routage | `R1# show ip route` | 9 routes `C` et 9 routes `L` |
| VLAN | `SW4# show vlan brief` | VLAN 30, 40, 99, 999 |
| Trunks | `SW1# show interfaces trunk` | Gi0/1, Fa0/1, Fa0/2 : natif 99, VLAN 10, 20, 99 |
| Même VLAN | `ping 172.16.0.12` depuis PC1 | Réponse OK |
| Autre VLAN | `ping 172.16.0.194` depuis PC1 | Réponse OK (via R1) |
| Autre bâtiment | `ping 172.16.0.130` depuis PC1 | Réponse OK |
| Vers les serveurs | `ping 172.16.1.34` depuis PC1 | Réponse OK |
| Chemin | `tracert 172.16.0.130` depuis PC1 | 2 sauts : 172.16.0.1, puis 172.16.0.130 |
| Gestion | `ping 172.16.1.99` depuis PC-Admin | Réponse OK |
| SSH | `ssh -l admin 172.16.1.91` depuis PC-Admin | Connexion acceptée |
| Ports parqués | `SW2# show interfaces status` | Fa0/3 à Fa0/24 en `disabled`, VLAN 999 |

---

## 🔧 Défis de dépannage

Casse un élément à la fois, puis retrouve la panne avec les commandes `show` et `ping` :
1. Mets le masque 255.255.255.0 sur PC1 au lieu de 255.255.255.128.
2. Écris `encapsulation dot1Q 30` sur `Gi0/0.20`.
3. Retire le VLAN 40 du trunk SW4 – SW5 : `switchport trunk allowed vlan remove 40`.
4. Mets une mauvaise passerelle sur PC6.
5. Supprime `ip default-gateway` sur SW5, puis tente un SSH depuis PC-Admin.
6. **Bonus VLSM :** ajoute un VLAN 70 « VISITEURS » de 5 postes dans le bâtiment C avec le bloc libre 172.16.1.104/29.

---

## 💡 Points clés

| 🔑 Concept | 📖 Explication |
|---|---|
| VLSM | Chaque sous-réseau a la taille dont il a besoin, du plus grand au plus petit |
| Hôtes utilisables | 2ⁿ − 2 : on retire l'adresse du réseau et celle du broadcast |
| Router-on-a-stick | Une interface physique découpée en sous-interfaces 802.1Q |
| VLAN natif | Identique des deux côtés d'un trunk, avec `native` sur la sous-interface du routeur |
| VLAN local | Un numéro de VLAN n'a de sens que dans son domaine de couche 2 (VLAN 99 réutilisé dans 3 bâtiments) |
| ip default-gateway | Permet à un switch de couche 2 de répondre hors de son sous-réseau |
| Masque d'un poste | Un masque faux fait croire au poste qu'une destination est locale |
| ARP | Le premier ping perd souvent un paquet : le temps de résoudre l'adresse MAC |

---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant — Réseau Informatique et cybersécurité, Pigier Bénin
📡 Préparation CCNA 200-301
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
