# SmartGym AI

Projet de recherche et développement du Master 2 AI & Data Science — SUP'RH, année universitaire 2026–2027.

SmartGym AI est un MVP de suivi sportif destiné aux salles de sport. Il utilise la vision par ordinateur pour estimer la pose, compter les répétitions (squats et pompes), expérimenter un indicateur d'amplitude et afficher l'historique des séances.

## Équipe

- **BAUMBILIA John** — `johnbaumbilia@gmail.com`
- **MULONGO Christian** — `mulongochristian044@gmail.com`
- **CISSE Yahya** — `yahcisse377@gmail.com`
- **SOW Aliou** — `sow79226@gmail.com`
- **Encadrant : M. TALHAOUI Mohamed Amine** — `t.med.amine@gmail.com`

## Objectifs du dépôt

1. Développer le pipeline d'estimation de pose et de comptage de répétitions.
2. Évaluer le comptage selon l'angle de caméra et les situations d'occlusion.
3. Documenter une évaluation reproductible avec un jeu de test annoté.
4. Construire progressivement le tableau de bord d'historique.
5. Préparer les éléments de l'article scientifique et la validation terrain.

## Structure

```text
smartgym-ai/
├── app/                    # Interface et tableau de bord
├── data/                   # Données anonymisées ou instructions de téléchargement
├── docs/                   # Rapport, protocole et article
├── notebooks/              # Analyses exploratoires et expériences
├── paper/                  # Synthèse bibliographique et manuscrit
├── src/                    # Code source du pipeline IA
├── tests/                  # Tests unitaires et jeux de tests minimaux
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

## Démarrage rapide

```bash
git clone https://github.com/BAUMBILIA/smartgym-ai.git
cd smartgym-ai
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # lorsqu'il sera ajouté
```

Le projet étant en phase de cadrage, chaque module doit documenter ses dépendances et fournir un exemple minimal d'exécution.

## Backlog initial

Les premières fonctionnalités sont suivies dans les [Issues](https://github.com/BAUMBILIA/smartgym-ai/issues) et les Pull Requests :

- comptage des répétitions sur squat et pompes ;
- estimation d'amplitude expérimentale ;
- historique des séances ;
- jeu de test annoté et mesure MAE ;
- comparaison selon l'angle de caméra et l'occlusion ;
- synthèse des 20 articles ;
- validation terrain auprès de salles partenaires.

## Données et éthique

Ne jamais pousser de vidéo d'abonné, donnée personnelle, visage identifiable ou secret dans Git. Les données de recherche doivent être anonymisées, consenties et stockées hors du dépôt lorsque nécessaire. Voir [SECURITY.md](SECURITY.md).

## Licence

Licence à définir par l'équipe et l'établissement avant diffusion publique.
