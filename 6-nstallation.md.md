# ⚙️ Installation & Lancement du ProjetAPI

## 🔧 Prérequis
- Python 3.10+
- Git installé
- (Optionnel) Visual Studio Code ou tout autre IDE

---

## 🚀 Étapes d’installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<ton_nom_utilisateur>/<nom_du_repo>.git
cd <nom_du_repo>

# 2. Créer un environnement virtuel
python -m venv venv

# 3. Activer l’environnement
# Sous Windows :
venv\Scripts\activate
# Sous Linux/Mac :
source venv/bin/activate

# 4. Installer les dépendances
pip install -r requirements.txt

# 5. Lancer le serveur
uvicorn main:app --reload



# Base URL | http://127.0.0.1:8000 | API locale
# Documentation Swagger | http://127.0.0.1:8000/docs | Interface interactive
# Documentation ReDoc | http://127.0.0.1:8000/redoc | Documentation alternative

                 | URL                                                        | Description               |
| ------------------------- | ---------------------------------------------------------- | ------------------------- |
| **Base URL**              | [http://127.0.0.1:8000/](http://127.0.0.1:8000)             | API locale                |
| **Documentation Swagger** | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)   | Interface interactive     |
| **Documentation ReDoc**   | [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc) | Documentation alternative |
