# Rome — Quiz de révision 6ème

Quiz interactif de 50 questions sur "Rome, du mythe à l'histoire" pour une classe de 6ème.

## Déploiement Vercel

### Option 1 : Via GitHub (recommandé)

```bash
# 1. Crée un repo sur GitHub (sans rien initialiser)
#    https://github.com/new → "rome-quiz"

# 2. Pousse le code
git remote add origin https://github.com/TON_COMPTE/rome-quiz.git
git branch -M main
git push -u origin main

# 3. Va sur https://vercel.com/import
#    Connecte ton GitHub, choisis le repo "rome-quiz"
#    Framework → Other
#    Root Directory → ./
#    Build Command → laisser vide
#    Output Directory → .
#    Clique "Deploy"
```

### Option 2 : Via Vercel CLI

```bash
npm i -g vercel
vercel login
vercel --prod
```

Le site sera accessible à `https://rome-quiz.vercel.app` et tu peux configurer un custom domain.

## Fonctionnalités

- 50 questions progressives (Facile → Synthèse)
- Saisie libre + vérification intelligente par mots-clés
- Score : Facile=1pt / Moyen=2pts / Difficile=3pts / Synthèse=4pts (max 110pts)
- Feedback immédiat (correct/incorrect + correction)
- Écran de fin avec note et appréciation
- Navigation au clavier (Entrée pour valider/suivant)
