# Labs Réseaux — Cisco Packet Tracer

Deux architectures réseaux conçues et configurées sous **Cisco Packet Tracer** dans le cadre de ma formation en cybersécurité et réseaux.

## 1. Analyse ARP, ICMP et Fragmentation IPv4
Fichier : [`topologies/arp_icmp_ipv4_fragmentation.pkt`](topologies/arp_icmp_ipv4_fragmentation.pkt)

Topologie multi-sous-réseaux mise en place pour observer et valider le fonctionnement bas niveau d'IPv4 :
- Résolution d'adresses **ARP** en réseau local (diffusion / unicast) et passage par une passerelle par défaut.
- Diagnostics réseau via **ICMP** (`ping`, `tracert`, analyse des messages d'erreur).
- **Fragmentation et refragmentation IPv4** entre segments à MTU différents (`1500` → `1000` octets) et comportement du drapeau *Don't Fragment* (`DF`).

## 2. Routage Statique, RIPv2 et OSPF
Fichier : [`topologies/routage_statique_ripv2_ospf.pkt`](topologies/routage_statique_ripv2_ospf.pkt)

Architecture multi-routeurs Cisco dédiée à l'interconnexion et à la résilience du routage :
- Configuration de **routes statiques**, d'une route par défaut (`0.0.0.0/0`) et d'une **route statique flottante** de secours (distance administrative ajustée).
- Déploiement du routage dynamique **RIPv2** (`no auto-summary`, interfaces passives).
- Configuration d'**OSPF** (aire `0`), réglage manuel du coût des liens (`ip ospf cost`) et test de bascule automatique en cas de coupure d'un lien.

## Utilisation
Ouvrir les fichiers `.pkt` du dossier `topologies/` avec **Cisco Packet Tracer**.
