# 📌 TP – De Git Flow au Pipeline DevOps
Bachelor 3 Informatique – Module Versionning & Gestion de Projet

Bienvenue dans le wiki du TP. Ce projet vous guide du travail collaboratif jusqu’à l’automatisation DevOps avec GitHub Actions.

---

## 📑 Navigation

- [1️⃣ Objectifs & Règles d’Équipe](1-Objectifs-Regles-equipe.md)
- [2️⃣ Projet & Endpoints](2-Projet-Endpoints.md)
- [3️⃣ Git Flow & Développement Collaboratif](3-GitFlow-Developpement.md)
- [4️⃣ CI/CD & Release Finale](4-CICD-Release.md)

---

✅ Ce TP est conçu pour :
- travailler en équipe
- utiliser Git Flow
- faire des Pull Requests avec revue
- résoudre des conflits
- automatiser la qualité
- publier une Release officielle


# Structure du Projet
```
ProjetAPI/
├── .github/
│   └── workflows/
│       ├── llm-review.yml
│       └── ci.yml
├── routes/
│   ├── post_project.py
│   ├── get_projects.py
│   ├── get_project_by_id.py
│   ├── update_grade.py
│   ├── delete_project.py
│   ├── get_projects_by_course.py
│   └── __init__.py
├── main.py
├── models.py
├── db.json
├── .pre-commit-config.yaml
├── .gitignore
├── requirements.txt
└── README.md
```

## Description des fichiers

### Dossier .github/workflows/

#### llm-review.yml
Workflow GitHub Actions pour la revue de code automatisée par LLM (Large Language Model).

#### ci.yml
Workflow GitHub Actions pour l'intégration continue (tests automatiques, linting, etc.).

### Fichiers principaux

#### main.py
Point d'entrée principal de l'application FastAPI. Configure le serveur et enregistre toutes les routes.

#### models.py
Définit les modèles de données Pydantic utilisés pour la validation des requêtes et réponses.

#### db.json
Base de données JSON locale pour le stockage des projets.

### Dossier routes/

#### post_project.py
Route pour créer un nouveau projet.

#### get_projects.py
Route pour récupérer la liste de tous les projets.

#### get_project_by_id.py
Route pour récupérer un projet spécifique par son ID.

#### update_grade.py
Route pour mettre à jour la note d'un projet.

#### delete_project.py
Route pour supprimer un projet.

#### get_projects_by_course.py
Route pour filtrer les projets par cours.

#### __init__.py
Fichier d'initialisation du package routes.

### Fichiers de configuration

#### .pre-commit-config.yaml
Configuration des hooks pre-commit pour maintenir la qualité du code.

#### .gitignore
Liste des fichiers et dossiers à ignorer par Git (venv, __pycache__, etc.).

#### requirements.txt
Liste des dépendances Python nécessaires au projet.

#### README.md
Documentation principale du projet.