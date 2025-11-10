# 🌿 Workflow Git - Gestion des branches

## 🚀 Créer la branche develop
```bash
git switch -c develop
git push -u origin develop
```

✅ **Définir `develop` comme branche par défaut sur GitHub** dans les paramètres du dépôt.

## 👥 Workflow pour chaque membre

### 1️⃣ Se mettre à jour
```bash
git switch develop
git pull origin develop
```

### 2️⃣ Créer la branche feature
```bash
git switch -c feature/nom-feature
```

### 3️⃣ Faire des commits clairs
```bash
git commit -m "Feat: Add POST /projects (fixes #1)"
```

**📝 Convention de nommage des commits :**
- `Feat:` ✨ Nouvelle fonctionnalité
- `Fix:` 🐛 Correction de bug
- `Docs:` 📚 Documentation
- `Style:` 💄 Formatage du code
- `Refactor:` ♻️ Refactorisation
- `Test:` ✅ Ajout de tests

### 4️⃣ Pousser la branche
```bash
git push origin feature/nom-feature
```

### 5️⃣ Ouvrir une Pull Request vers develop

- 🔗 Créer une PR sur GitHub depuis `feature/nom-feature` vers `develop`
- 🔗 Lier l'Issue correspondante : `Closes #numéro` ou `Fixes #numéro`
- ✅ **2 reviewers obligatoires** avant de merger
- 🔁 Appliquer les corrections si demandées

## 🔥 Résolution des conflits

Si une PR a un conflit avec `develop` :
```bash
git switch feature/ma-branch
git merge develop
```

Résoudre les conflits manuellement, puis :
```bash
git add .
git commit
git push
```

## 💡 Bonnes pratiques

- 🔄 Toujours partir de `develop` à jour
- 🌱 Créer une branche par fonctionnalité
- 📦 Faire des commits atomiques et descriptifs
- 🧪 Tester localement avant de pousser
- 👀 Demander une revue de code avant de merger

## 🧭 Navigation

- ➡️ Continuer : [4️⃣ CI/CD & Release Finale](./4-CICD-Release.md)
- ⬅️ Retour : [Accueil](./Home.md)