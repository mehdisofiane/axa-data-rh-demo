# OptimData Solutions — Power Platform &amp; Data RH

Site web de démonstration **interactif** présentant cinq projets Power Platform au service d'une Direction Data RH. Réalisé par **OptimData Solutions** — *« Make your data speaks. »*

🔗 **Site en ligne :** https://mehdisofiane.github.io/axa-data-rh-demo/

## Contenu

- **Landing page animée** — identité OptimData Solutions et accès rapide.
- **Profil** — expertise Power Platform &amp; Data RH (Power Apps, Dataverse, Power Automate, SharePoint, Power BI, gouvernance/ALM).
- **Contexte** — le point de départ d'une équipe Data RH et l'apport de la plateforme.
- **5 projets détaillés** — MyOnboarding, Talent Review, HR Data Quality Hub, HR Cockpit, Mobility Portal. Cliquez une carte pour le contexte, la solution, la capture, la fiche technique et les bénéfices.
- **Dossier technique** — architecture, modèle de données, automatisation, gouvernance, démarche, objections.

## Technologies illustrées

Power Apps (Canvas &amp; piloté par modèle) · Microsoft Dataverse · Power Automate · Listes SharePoint · Power BI.

## Structure du dépôt

```
axa-data-rh-demo/
├── index.html     # Site complet, autonome (CSS, JS, logo et visuels intégrés)
├── README.md
└── LICENSE
```

> Le site est volontairement **mono-fichier** : `index.html` embarque les styles, les scripts, le logo (SVG) et les images (base64). Aucune dépendance, aucun build — il s'ouvre aussi en local par double-clic.

## Publier / mettre à jour via GitHub Pages

GitHub Pages est activé sur la branche `main`, dossier `/ (root)`. Tout commit sur `main` redéploie automatiquement le site en moins d'une minute.

Pour mettre à jour : modifiez `index.html`, puis re-téléversez-le via **Add file → Upload files**, ou en ligne de commande :

```bash
git add . && git commit -m "Mise à jour" && git push
```

---

*Site de démonstration — les écrans et chiffres sont des maquettes illustratives à des fins de présentation.*
