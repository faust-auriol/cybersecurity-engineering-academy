# LAB 01 — Inventaire et cartographie Debian 13

**Objectif :** dresser un état des lieux non intrusif de la machine avant toute opération de durcissement.

## Règles
- Ne pas désactiver de service.
- Ne pas modifier le pare-feu, les interfaces ou les comptes.
- Ne pas publier d'informations personnelles ou d'adresses publiques.
- Exécuter les commandes et conserver les résultats localement.

## Étapes
1. Informations système : `hostnamectl`
2. CPU : `lscpu`
3. Mémoire : `free -h`
4. Disques et systèmes de fichiers : `lsblk -f`
5. Interfaces réseau : `ip -br addr`
6. Ports en écoute : `sudo ss -lntup`
7. Services actifs : `systemctl --type=service --state=running`

## Questions d'analyse
- Quel noyau et quelle architecture CPU sont utilisés ?
- Quelle quantité de RAM est disponible ? Quelle différence entre mémoire utilisée, disponible et swap ?
- Quels systèmes de fichiers et points de montage sont présents ?
- Quelles interfaces sont actives ?
- Quels ports TCP/UDP sont en écoute et quels processus les détiennent ?
- Quels services sont actifs ? Lesquels sont nécessaires à ton usage ?
- Quelles informations supplémentaires faudrait-il collecter avant de conclure qu'un service est inutile ?

## Livrable
Un tableau : élément, observation, interprétation, risque éventuel, information manquante. Aucun changement de configuration n'est attendu à ce stade.
