# ✅ 4 – CI/CD & Release Finale

## ✅ Protection de branche
Dans GitHub → Settings → Branch Protection :
- `develop` doit exiger :
  ✅ Passage CI  
  ✅ 2 reviewers approuvés

---

## ✅ CI GitHub Actions
Créer `.github/workflows/ci.yml` :
- Lint
- Type-check
- Tests si existants
- Déclencheur : `pull_request` → `develop`

Si la CI échoue → merge impossible ✅

---

## 🔐 Secrets GitHub
| Secret | Usage |
|--------|-------|
| GEMINI_API_KEY | Revue IA |
| MAIL_USERNAME | Envoi mail |
| MAIL_PASSWORD | Mot de passe app |
| TEAM_EMAIL_LIST | emails des membres |

---

## 🤖 Workflow automatique LLM
Actions :
- Récupération du diff
- Analyse IA
- Commentaire automatique sur la PR
- Email à toute l’équipe

---

## ✅ Release finale
1. PR de `develop` → `main`
2. Merge

Tag :
```bash
git tag v1.0.0
git push origin v1.0.0
Créer la Release sur GitHub avec notes de version.


⬅️ Retour : [3️⃣ Git Flow & Développement](./3-GitFlow-Developpement.md)  
⬅️ Retour : [Accueil](./Home.md)