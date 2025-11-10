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


# 📁 Structure du Projet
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

## 📝 Description des fichiers

### ⚙️ GitHub Workflows

| Fichier | Description |
|---------|-------------|
| `llm-review.yml` | Revue de code automatisée par LLM |
| `ci.yml` | Intégration continue (tests, linting) |

### 🎯 Fichiers principaux

| Fichier | Description |
|---------|-------------|
| `main.py` | Point d'entrée de l'application FastAPI |
| `models.py` | Modèles de données Pydantic |
| `db.json` | Base de données JSON locale |

### 🛣️ Routes API

| Fichier | Description |
|---------|-------------|
| `post_project.py` | Créer un nouveau projet |
| `get_projects.py` | Récupérer tous les projets |
| `get_project_by_id.py` | Récupérer un projet par ID |
| `update_grade.py` | Mettre à jour la note d'un projet |
| `delete_project.py` | Supprimer un projet |
| `get_projects_by_course.py` | Filtrer les projets par cours |
| `__init__.py` | Initialisation du package routes |

### 🔧 Configuration

| Fichier | Description |
|---------|-------------|
| `.pre-commit-config.yaml` | Hooks pre-commit pour la qualité du code |
| `.gitignore` | Fichiers ignorés par Git |
| `requirements.txt` | Dépendances Python |
| `README.md` | Documentation principale |