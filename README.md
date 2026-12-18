# Cisco Packet Tracer — Labs Réseaux & Sécurité (LST Cybersécurité)

Série de travaux pratiques réalisés sous **Cisco Packet Tracer** dans le cadre des modules *Réseau Local* et *Réseau Internet* (FST Fès).

## Labs couverts

| Lab | Thème | Concepts & Commandes Cisco IOS |
| :--- | :--- | :--- |
| **TP 2** | VLAN & Filtrage Inter-VLAN | VLANs `802.1Q`, Trunk, VLAN natif, *Router-on-a-Stick*, Switch multicouche (`SVI` + `ip routing`), ACL étendues nommées |
| **TP 3** | WLAN & Sécurité Wi-Fi | Routeur sans fil, multi-AP en itinérance (`ESS`, canaux 1 & 6), DHCP centralisé, **WPA2-Enterprise + serveur RADIUS (AAA)** |
| **TP 4** | ARP, ICMP & Fragmentation IPv4 | Résolution ARP (broadcast/unicast, passerelle), diagnostics `ping`/`tracert`, erreurs ICMP, fragmentation & refragmentation (`MTU 1500 -> 1000`, `DF` / PMTUD) |
| **TP 5** | Routage Statique & Dynamique | Routes statiques, route par défaut (`0.0.0.0/0`), route statique flottante (`AD=5`), **RIPv2** (`no auto-summary`, `passive-interface`), **OSPF** (`area 0`, `ip ospf cost`, bascule sur panne) |

## Contenu du dépôt
- `topologies/` : fichiers Cisco Packet Tracer (`.pkt`) des labs TP 4 et TP 5
- `images/` : captures de topologies et tables de routage

![Topologie TP5 OSPF/RIP](images/22_topology_final.png)
