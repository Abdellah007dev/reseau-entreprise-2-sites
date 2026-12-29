# Réseau d’entreprise sur 2 sites (Cisco Packet Tracer)

Projet personnel : simulation du réseau d’une entreprise avec un siège et une agence.

![Schéma du réseau](captures/montage.png)

## Ce qui est en place
- 3 VLAN au siège et routage inter-VLAN (trunk 802.1Q)
- ACL : les invités n’accèdent ni aux autres services ni à l’agence
- DHCP sur les deux sites
- Routage OSPF entre le siège et l’agence
- NAT/PAT vers un serveur « Internet » simulé
- SSH sur le routeur du siège et ports inutilisés du switch du siège désactivés

## Plan d’adressage
| Réseau | Usage |
|---|---|
| 192.168.10.0/24 | Direction (VLAN 10) |
| 192.168.20.0/24 | Comptabilité (VLAN 20) |
| 192.168.30.0/24 | Invités (VLAN 30) |
| 192.168.40.0/24 | Agence |
| 10.0.0.0/30 | Lien entre les deux routeurs |
| 203.0.113.0/30 | Lien vers Internet (simulé) |

## Tests
**ACL : un invité est bloqué**
![ACL](captures/acl.png)

**OSPF : les routeurs sont voisins**
![OSPF](captures/ospf.png)

**NAT : traduction des adresses**
![NAT](captures/nat.png)

## Ouvrir le projet
Télécharger `reseau_v2.pkt` et l’ouvrir avec Cisco Packet Tracer.

## Améliorations possibles
- Limiter l’accès SSH aux postes autorisés
- Ajouter un lien de secours entre les deux sites
