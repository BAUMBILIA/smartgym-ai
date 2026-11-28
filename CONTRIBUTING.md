# Contribuer à SmartGym AI

## Workflow recommandé

1. Ouvrir une **Issue** pour décrire le besoin, l'hypothèse ou le bug.
2. Créer une branche courte depuis `main` :
   - `feature/nom-fonctionnalite`
   - `research/nom-experience`
   - `docs/nom-document`
   - `fix/nom-correction`
3. Commiter régulièrement avec un message explicite, par exemple `feat: ajouter le comptage des squats`.
4. Ouvrir une Pull Request vers `main` en indiquant l'Issue concernée, les tests réalisés et les limites connues.
5. Demander au moins une revue avant fusion.

## Définition de terminé

Une contribution est terminée lorsque le code est lisible, documenté, testé si applicable, reproductible avec les instructions du README et qu'elle ne contient aucune donnée personnelle ou secret.

## Recommandations pour les expériences IA

Chaque expérience doit préciser : modèle ou méthode, version des dépendances, source des données, critères d'inclusion, angle de caméra, conditions d'occlusion, métrique utilisée et résultat (notamment le MAE). Les notebooks ne doivent pas contenir de données sensibles ni de clés d'API.

## Règles de revue

Les revues vérifient la justesse fonctionnelle, la reproductibilité, la confidentialité des données et la cohérence avec la question de recherche. Les décisions importantes sont résumées dans l'Issue ou la Pull Request correspondante.
