# Architecture OSPFv2 Multi-Aires, Virtual Link et Aires Spéciales sous GNS3

Ce dépôt présente la mise en œuvre et l'optimisation d'un réseau **OSPFv2 multi-aires** sur cinq routeurs **Cisco 3725** (modules `NM-4T` et `GT96100-FE`) sous **GNS3**. Ce projet démontre le raccordement logique d'une aire isolée au backbone via un *Virtual Link* ainsi que la réduction de l'empreinte mémoire (RAM) grâce aux aires spéciales (*Stub*, *Totally Stubby*, *NSSA* et *Totally NSSA*).

![Topologie OSPF](images/topology_ospf.jpg)

## Objectifs du laboratoire
* Déployer OSPFv2 (processus 10) sur quatre aires (`Area 0`, `Area 1`, `Area 2`, `Area 3`) avec redistribution sélective filtrée par `route-map`.
* Raccorder l'Area 3 au backbone (`Area 0`) à travers l'Area 2 via un **Virtual Link** entre `R3` et `R4`.
* Comparer l'impact des aires spéciales (*Stub*, *Totally Stubby*, *NSSA* et *Totally NSSA*) sur la table de routage et la consommation mémoire des routeurs d'extrémité.

## Plan d'adressage

| Routeur | Interface GNS3 | Adresse IPv4 / Masque | Aire OSPF | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `Loopback0` \| `Loopback1-4` | `1.1.1.1/24` \| `11.1.1-4.1/24` | Area 1 / Ext. | Passive (P2P) / Redistribuées |
| **R1** | `Serial1/0` | `12.1.1.1/30` | Area 1 | Liaison série vers R2 |
| **R2** | `Loopback0` \| `Loopback1` | `2.2.2.2/24` \| `22.2.2.2/24` | Area 1 / Area 0 | ABR (Area 1 <-> Area 0) |
| **R2** | `Serial1/0` \| `FastEthernet0/0` | `12.1.1.2/30` \| `23.1.1.1/30` | Area 1 / Area 0 | DCE vers R1 / LAN vers R3 |
| **R3** | `Loopback0` \| `Loopback1` \| `Lo130` | `3.3.3.3/24` \| `33.3.3.3/24` \| `130.1.1.3/32` | Area 2 / Area 0 / Ext. | ABR (Area 0 <-> Area 2) + Ext. |
| **R3** | `FastEthernet0/0` \| `Serial1/0` | `23.1.1.2/30` \| `34.1.1.1/30` | Area 0 / Area 2 | LAN vers R2 / DCE vers R4 |
| **R4** | `Loopback0` \| `Loopback1` | `4.4.4.4/24` \| `44.4.4.4/24` | Area 2 / Area 3 | ABR (via Virtual Link) |
| **R4** | `Serial1/0` \| `FastEthernet0/0` | `34.1.1.2/30` \| `45.1.1.1/30` | Area 2 / Area 3 | Lien vers R3 / LAN vers R5 |
| **R5** | `Loopback0` \| `Loopback1-4` | `5.5.5.5/24` \| `55.5.1-4.1/24` | Area 3 / Ext. | Passive (P2P) / Redistribuées |
| **R5** | `FastEthernet0/0` | `45.1.1.2/30` | Area 3 | LAN vers R4 |

## 1. Raccordement de l'Area 3 via Virtual Link (Task 2)

L'Area 3 n'étant pas physiquement reliée à l'Area 0, un lien virtuel est établi à travers l'Area 2 entre `R3` (`100.0.0.3`) et `R4` (`100.0.0.4`) :

```ios
! Sur R3 :
router ospf 10
 area 2 virtual-link 100.0.0.4

! Sur R4 :
router ospf 10
 area 2 virtual-link 100.0.0.3
```

* **Propagation complète des routes inter-aires (`O IA`) et externes (`O E2`) sur R1 et R5 (`show ip route ospf`) :**

![Routes R1 après Virtual Link](images/r1_ospf_routes.jpg)
![Routes R5 avant et après Virtual Link](images/r5_ospf_routes.jpg)

## 2. Optimisation par Aires Spéciales et Analyse RAM (Tasks 3 à 6)

### Task 3 : Area 1 en Stub Area (R1 et R2)
Blocage des annonces externes (LSA Types 4 et 5) dans l'Area 1 (`area 1 stub`). La mémoire RAM sur R1 passe de **19 908 bytes** à **17 100 bytes** :

![RAM R1 avant Stub](images/r1_ram_before_stub.jpg)
![RAM R1 après Stub](images/r1_ram_after_stub.jpg)

### Task 4 : Area 3 en Totally Stubby Area (R4 et R5)
Blocage des LSA Types 3, 4 et 5 sur l'ABR R4 (`area 3 stub no-summary`). La mémoire RAM sur R5 chute de **18 248 bytes** à **5 616 bytes** :

![RAM R5 avant Totally Stubby](images/r5_ram_before_totally_stub.jpg)
![RAM R5 après Totally Stubby](images/r5_ram_after_totally_stub.jpg)

### Task 5 : Aires NSSA (Area 1 sans défaut & Area 3 avec défaut)
Conversion en *Not-So-Stubby Area* (`area X nssa`) permettant la redistribution locale via LSA Type 7, avec injection d'une route par défaut (`default-information-originate`) sur R4 pour l'Area 3 :

![RAM R1 NSSA](images/r1_ram_nssa.jpg)
![RAM R5 NSSA](images/r5_ram_nssa.jpg)

### Task 6 : Area 1 en Totally NSSA avec coût par défaut à 50 (R2)
Application de `area 1 nssa no-summary` et `area 1 default-cost 50` sur R2. La mémoire sur R1 descend à **5 616 bytes** et la route par défaut `O*IA 0.0.0.0/0` apparaît avec une métrique totale de **114** (`50 + 64`) :

![RAM et métrique R1 Totally NSSA](images/r1_ram_totally_nssa.jpg)

## Tableau Récapitulatif de l'Occupation Mémoire (RAM)

| Étape | Routeur | Configuration de l'aire OSPF | Mémoire RAM totale |
| :--- | :--- | :--- | :--- |
| **Task 3a** | **R1** | Area 1 Normale *(Avant Stub)* | **19 908 bytes** |
| **Task 3c** | **R1** | Area 1 **Stub** *(sans LSA 4/5)* | **17 100 bytes** |
| **Task 4a** | **R5** | Area 3 Normale *(Avant Totally Stubby)* | **18 248 bytes** |
| **Task 4c** | **R5** | Area 3 **Totally Stubby** *(sans LSA 3/4/5)* | **5 616 bytes** |
| **Task 5b** | **R1** | Area 1 **NSSA** *(sans route par défaut)* | **16 972 bytes** |
| **Task 5e** | **R5** | Area 3 **NSSA** *(avec route par défaut `O*N2`)* | **17 100 bytes** |
| **Task 6b** | **R1** | Area 1 **Totally NSSA** *(coût 50 -> métrique 114)* | **5 616 bytes** |

## Compétences acquises
* **Architecture OSPF hiérarchique multi-aires :** Conception et déploiement d'un réseau segmenté (`Area 0` à `Area 3`) avec redistribution sélective filtrée par `route-map`.
* **Résolution de contraintes topologiques :** Mise en œuvre d'un *Virtual Link* pour raccorder logiquement une aire distante au backbone OSPF.
* **Optimisation des ressources matérielles (RAM / CPU) :** Maîtrise des aires spéciales (*Stub*, *Totally Stubby*, *NSSA* et *Totally NSSA*) permettant de réduire jusqu'à 70 % l'empreinte mémoire des routeurs d'extrémité tout en conservant la connectivité externe.

## Structure du dépôt
* `configs/` : Fichiers de configuration complets (`R1.cfg` à `R5.cfg`).
* `images/` : Topologie GNS3 et relevés de tables de routage et mémoire RAM.

