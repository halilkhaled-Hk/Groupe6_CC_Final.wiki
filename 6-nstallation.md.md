# ⚙️ Installation & Lancement du ProjetAPI

Cette page décrit les étapes complètes pour installer et exécuter le projet **ProjetAPI**, une API REST développée avec **FastAPI** et **Pydantic** dans le cadre du TP *« De Git Flow au Pipeline DevOps »*.

---

## 🔧 Prérequis

Avant de commencer, assurez-vous d’avoir installé les outils suivants sur votre machine :

- 🐍 **Python 3.10+**
- 🧰 **Git**
- 💻 *(Optionnel)* Un IDE tel que **Visual Studio Code**, **PyCharm** ou **VSCodium**

---

## 🚀 Étapes d’installation

Ouvrez un terminal (ou PowerShell sous Windows), puis exécutez les commandes ci-dessous :

```bash
# 1️⃣ Cloner le dépôt GitHub
git clone https://github.com/<ton_nom_utilisateur>/<nom_du_repo>.git
cd <nom_du_repo>

# 2️⃣ Créer un environnement virtuel
python -m venv venv

# 3️⃣ Activer l’environnement virtuel
# Sous Windows :
venv\Scripts\activate
# Sous Linux / Mac :
source venv/bin/activate

# 4️⃣ Installer les dépendances nécessaires
pip install -r requirements.txt

# 5️⃣ Lancer le serveur FastAPI
uvicorn main:app --reload


## 🌍 Accès à l’API

Une fois le serveur démarré, l’API est accessible localement.  
Les interfaces de documentation interactives sont automatiquement générées par **FastAPI**.

| Type                     | URL                                                                 | Description                        |
|---------------------------|---------------------------------------------------------------------|------------------------------------|
| **Base URL**              | [http://127.0.0.1:8000](http://127.0.0.1:8000)                     | Point d’accès principal de l’API   |
| **Documentation Swagger** | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)           | Interface interactive *(Swagger UI)* |
| **Documentation ReDoc**   | [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)         | Documentation alternative *(ReDoc)* |

---

## ✅ Vérification rapide

Pour vérifier que tout fonctionne correctement :

1. Accédez à **[http://127.0.0.1:8000](http://127.0.0.1:8000)**  
   Vous devriez voir le message suivant :
   ```json
   {"message": "Bienvenue sur ProjetAPI - FastAPI"}

