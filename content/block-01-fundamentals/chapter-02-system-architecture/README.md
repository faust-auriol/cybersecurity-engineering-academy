# Chapitre 02 — Architecture des systèmes informatiques

**Statut : en cours — validation non acquise.** Ne pas commencer le chapitre suivant avant correction du laboratoire et de l'évaluation.

## 1. Objectifs
Comprendre les couches d'un système informatique, le démarrage, les frontières de privilèges, l'exécution des programmes, les architectures applicatives et les frontières de confiance.

## 2. Matériel et firmware
- **CPU** : exécute les instructions et coordonne les opérations.
- **RAM** : mémoire de travail volatile.
- **Stockage** : conserve durablement systèmes, programmes et données.
- **Carte réseau** : connecte la machine à un réseau.
- **Firmware** : logiciel bas niveau initialisant le matériel. BIOS/UEFI prépare le démarrage.
- **Secure Boot** : vérifie la confiance des composants de démarrage selon la chaîne de clés configurée. Il réduit certains risques de bootkits, mais ne garantit pas à lui seul la sécurité du système.

## 3. Démarrage et système d'exploitation
Le firmware initialise la plateforme puis lance un chargeur de démarrage. Celui-ci charge le noyau. Le noyau initialise les composants essentiels et lance le processus d'initialisation, qui démarre les services. Le détail dépend du système et de sa configuration.

## 4. Espace noyau et espace utilisateur
Le noyau fonctionne avec des privilèges élevés et gère mémoire, processus, pilotes et accès matériels. Les applications ordinaires fonctionnent en espace utilisateur avec des privilèges limités. Elles sollicitent les services du noyau via des appels système. Cette séparation limite l'impact d'une application compromise, sans supprimer les risques liés aux vulnérabilités du noyau ou à une élévation de privilèges.

## 5. Programme, processus et service
- **Programme** : fichier contenant des instructions exécutables.
- **Processus** : instance d'un programme en cours d'exécution, avec son espace mémoire et ses ressources.
- **Service** : composant fournissant une fonction en arrière-plan, souvent géré par le système d'initialisation. Un service peut lancer un ou plusieurs processus.

## 6. Architecture client-serveur et trois tiers
- **Frontend** : interface avec l'utilisateur.
- **Backend** : logique métier, contrôles et API.
- **Base de données** : stockage et requêtes sur les données.
Les autorisations doivent être vérifiées côté serveur. Un client est contrôlable par l'utilisateur et ne constitue pas une frontière de confiance.

## 7. Frontières de confiance et surface d'attaque
Une frontière de confiance sépare des composants ou zones ayant des niveaux de confiance différents. La surface d'attaque comprend les interfaces, ports, services, API, identités et chemins par lesquels un acteur peut interagir avec le système.

## 8. Segmentation
Séparer les zones Web, applicative, base de données et administration. N'autoriser que les flux nécessaires. Une compromission du serveur Web ne doit pas donner automatiquement un accès réseau à tous les systèmes internes.

## 9. TP — Inventaire sans modification
Sur Debian 13, exécuter :
```bash
hostnamectl
lscpu
free -h
lsblk -f
ip -br addr
sudo ss -lntup
systemctl --type=service --state=running
```
Ne désactive aucun service. Masque les noms d'hôtes, adresses IP publiques, noms d'utilisateurs et données personnelles avant de partager les résultats.

## 10. Évaluation théorique
1. Différence entre matériel, firmware et système d'exploitation ?
2. Espace noyau et espace utilisateur : différences et enjeu de sécurité ?
3. Programme, processus et service : explique avec un exemple.
4. Rôles du frontend, backend et base de données. Pourquoi le frontend ne doit-il pas décider seul des autorisations ?
5. Quels risques si PostgreSQL est directement exposé à Internet ? Propose des mesures.
6. Définis frontière de confiance et surface d'attaque avec des exemples.
7. Comment la segmentation réseau limite-t-elle les conséquences d'un serveur Web compromis ?
8. À quoi sert précisément `sudo ss -lntup` ?

## 11. Critères de validation
- Expliquer les couches et les mécanismes sans confusion.
- Interpréter les commandes d'inventaire et leurs sorties.
- Identifier les services exposés et justifier les risques.
- Proposer une segmentation cohérente et des contrôles adaptés.
- Répondre aux huit questions avec précision.
