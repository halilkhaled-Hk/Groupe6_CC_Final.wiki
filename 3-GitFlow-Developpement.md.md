# 🚀 Créer develop :
# git switch -c develop
# git push -u origin develop

# ✅ Définir develop comme branche par défaut sur GitHub.

# 👥 Workflow pour chaque membre

# 1️⃣ Se mettre à jour
# git switch develop
# git pull origin develop

# 2️⃣ Créer la branche feature
# git switch -c feature/nom-feature

# 3️⃣ Commit clair
# git commit -m "Feat: Add POST /projects (fixes #1)"

# 4️⃣ Pousser
# git push origin feature/nom-feature

# 5️⃣ Ouvrir une Pull Request vers develop
# 🔗 Lier l’Issue :  #numéro
# ✅ 2 reviewers obligatoires
# 🔁 Corrections si demandées

# 🔥 Conflits
# Si une PR a un conflit :
# git switch feature/ma-branch
# git merge develop
# git add .
# git commit
# git push

# ➡️ Continuer : [4️⃣ CI/CD & Release Finale](./4-CICD-Release.md)
# ⬅️ Retour : [Accueil](./Home.md)
