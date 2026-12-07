# Cybersecurity Engineering Academy

Plateforme pédagogique de formation approfondie en ingénierie de la cybersécurité, ouverte aux apprenants.

## Accès
- Portail : https://faust-auriol.github.io/cybersecurity-engineering-academy/
- Guide de démarrage : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/guide-demarrage.html
- Cursus : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/cursus-complet.html
- Catalogue des TP : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/labs/index.html
- Projets : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/projects/index.html
- Examens transversaux corrigés : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/evaluations/examens-transversaux-corriges.html
- Examens corrigés des modules 18 à 24 : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/evaluations/examens-modules-18-24.html
- Catalogue des 24 TP : https://faust-auriol.github.io/cybersecurity-engineering-academy/content/labs/index.html

## Publication
Le dépôt contient un workflow GitHub Actions dans `.github/workflows/pages.yml`. Chaque mise à jour de la branche `main` déclenche une publication GitHub Pages. Vérifier l'onglet **Actions** pour confirmer que le dernier déploiement est terminé avec succès.

## Structure
- `index.html` : tableau de bord et navigation.
- `assets/css/style.css` : thème commun blanc, noir et bleu.
- `assets/js/app.js` : navigation, journal local et export.
- `content/chapitres/` et `content/chapters/` : cours des 17 chapitres du tronc initial et des 7 modules d'approfondissement (24 modules au total).
- `content/labs/` : fiches de TP, consignes, corrections et critères de recette.
- `content/projets/` : sept projets d'ingénierie et annexes techniques.
- `content/evaluations/` : examens transversaux et solutions de référence.

## Méthode pédagogique
Chaque chapitre articule concepts, mécanismes, étude de cas, TP, correction, QCM et références. La maîtrise doit être démontrée par une explication, des tests reproductibles, des résultats positifs et négatifs et une analyse des limites. L'atelier d'administration et de durcissement du bloc 01 est un atelier transversal de consolidation, distinct des 24 modules du cursus.

Cette plateforme est un support de formation : elle ne délivre aucun diplôme ni certification accréditée.

## Sécurité des laboratoires
Les exercices offensifs sont réservés aux machines, réseaux et applications possédés ou couverts par une autorisation explicite. Utiliser des données fictives, protéger les secrets et documenter le périmètre.

## Données locales
Le journal de formation et les notes sont stockés dans le navigateur de l'utilisateur. L'export permet de sauvegarder les notes au format JSON. Ne jamais committer de mots de passe, tokens, clés privées, journaux sensibles ou captures non anonymisées.
