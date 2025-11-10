# Installation et Configuration

## Cloner le dépôt GitHub
git clone https://github.com/<ton_nom_utilisateur>/<nom_du_repo>.git
cd <nom_du_repo>

## Créer un environnement virtuel
python -m venv venv

## Activer l'environnement virtuel

### Sous Windows :
venv\Scripts\activate

### Sous Linux / Mac :
source venv/bin/activate

## Installer les dépendances nécessaires
pip install -r requirements.txt

## Lancer le serveur FastAPI
uvicorn main:app --reload

# Accès à l'API

Une fois le serveur démarré, l'API est accessible localement.  
Les interfaces de documentation interactives sont automatiquement générées par **FastAPI**.

| Type                     | URL                                                                 | Description                        |
|---------------------------|---------------------------------------------------------------------|------------------------------------|
| **Base URL**              | [http://127.0.0.1:8000](http://127.0.0.1:8000)                     | Point d'accès principal de l'API   |
| **Documentation Swagger** | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)           | Interface interactive *(Swagger UI)* |
| **Documentation ReDoc**   | [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)         | Documentation alternative *(ReDoc)* |

# Vérification rapide

Pour vérifier que tout fonctionne correctement :

1. Accédez à **http://127.0.0.1:8000**  
   Vous devriez voir le message suivant :
   
   {"message": "Bienvenue sur ProjetAPI - FastAPI"}

2. Testez la documentation interactive sur **http://127.0.0.1:8000/docs**

# Dépannage

## Problème : Le serveur ne démarre pas
- Vérifiez que l'environnement virtuel est activé
- Assurez-vous que toutes les dépendances sont installées
- Vérifiez que le port 8000 n'est pas déjà utilisé

## Problème : Erreur d'importation de modules
pip install --upgrade -r requirements.txt


## 📑 Navigation

- [1️⃣ Objectifs & Règles d’Équipe](1-Objectifs-Regles-equipe.md)
- [2️⃣ Projet & Endpoints](2-Projet-Endpoints.md)
- [3️⃣ Git Flow & Développement Collaboratif](3-GitFlow-Developpement.md)
- [4️⃣ CI/CD & Release Finale](4-CICD-Release.md)
