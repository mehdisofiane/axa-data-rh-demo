# Power Platform &amp; Data RH — Démo AXA Partners

Site web de démonstration **interactif** présentant cinq projets Power Platform au service d'une Direction Data RH : pitch, projets détaillés (avec captures), questions/réponses d'entretien et dossier technique.

🔗 **Site en ligne :** `https://<votre-utilisateur>.github.io/axa-data-rh-demo/`
*(remplacez `<votre-utilisateur>` par votre nom d'utilisateur GitHub après activation de Pages)*

## Contenu

- **Landing page animée** — présentation et accès rapide.
- **5 projets interactifs** — MyOnboarding, Talent Review, HR Data Quality Hub, HR Cockpit, Mobility Portal. Cliquez une carte pour voir la capture et la fiche technique.
- **Pitch** — formats 30 s / pourquoi moi / messages clés.
- **Questions / Réponses** — 14 questions classiques d'entretien de mission, en accordéon.
- **Dossier technique** — architecture, modèle de données, automatisation, gouvernance, démarche, objections.

## Technologies illustrées

Power Apps (Canvas &amp; piloté par modèle) · Microsoft Dataverse · Power Automate · Listes SharePoint · Power BI.

## Structure du dépôt

```
axa-data-rh-demo/
├── index.html     # Site complet, autonome (CSS, JS et visuels intégrés)
├── README.md
├── .nojekyll      # Sert le site tel quel (pas de traitement Jekyll)
└── LICENSE
```

> Le site est volontairement **mono-fichier** : `index.html` embarque les styles, les scripts et les images (base64). Aucune dépendance, aucun build — il s'ouvre aussi en local par double-clic.

## Publier via GitHub Pages

1. Poussez ce dépôt sur GitHub.
2. **Settings → Pages → Build and deployment → Source : _Deploy from a branch_**.
3. Branche : `main`, dossier : `/ (root)`. Enregistrez.
4. Le site est disponible sous une minute à l'URL indiquée plus haut.

## Pousser en ligne de commande (alternative)

```bash
git init
git add .
git commit -m "Démo Power Platform Data RH"
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/axa-data-rh-demo.git
git push -u origin main
```

---

*Site de démonstration — les écrans et chiffres sont des maquettes illustratives à des fins de présentation.*
