# 🧮 Calculatrice Web — TP Séance 2

> Bachelor 3 SI · DevOps · GitHub Flow

## 📁 Architecture du projet

```
calculator-app/
├── public/
│   └── index.html                     ← Point d'entrée HTML
├── src/
│   ├── core/
│   │   ├── calculator.js              ← Orchestration des opérations
│   │   ├── history.js                 ← Gestion de l'historique
│   │   └── formatter.js               ← Utilitaires d'affichage
│   ├── features/
│   │   ├── addition-soustraction/     ← 👨‍💻 Développeur A
│   │   │   ├── operations.js
│   │   │   └── index.js
│   │   └── multiplication-division/   ← 👨‍💻 Développeur B
│   │       ├── operations.js
│   │       └── index.js
│   └── ui/                            ← 👨‍💻 Développeur C
│       ├── app.js
│       ├── components/
│       │   ├── display.js
│       │   └── history-panel.js
│       └── styles/
│           ├── variables.css
│           └── main.css
├── tests/
│   ├── unit/
│   │   ├── addition-soustraction.test.js
│   │   └── multiplication-division.test.js
│   └── integration/
│       └── calculator.test.js
├── docs/
│   └── github-flow.md
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   └── feature.md
│   └── PULL_REQUEST_TEMPLATE/
│       └── pull_request_template.md
├── .gitignore
├── package.json
└── README.md
```

## 👥 Répartition (GitHub Flow)

| Développeur | Branche | Responsabilité |
|-------------|---------|----------------|
| Développeur A | `feature/addition-soustraction` | `src/features/addition-soustraction/` |
| Développeur B | `feature/multiplication-division` | `src/features/multiplication-division/` |
| Développeur C | `feature/interface-html-css` | `src/ui/` + `public/` |

## 🔄 Workflow GitHub Flow

```bash
# 1. Chaque développeur crée sa branche depuis main
git checkout -b feature/addition-soustraction

# 2. Développement + commits
git add src/features/addition-soustraction/
git commit -m "feat: add addition and subtraction functions"

# 3. Push + Pull Request
git push origin feature/addition-soustraction
# → Ouvrir une PR sur GitHub → Review → Merge

# 4. Après merge, supprimer la branche
git branch -d feature/addition-soustraction
```

## 🚀 Lancement

```bash
npm install
npm start       # Lance le serveur local
npm test        # Lance les tests
npm run lint    # Vérifie le code
```
# Calculatrice-App
