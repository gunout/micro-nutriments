<div align="center">

# 🧬 Micronutriments — Console Physiologique

**Référentiel interactif des 13 vitamines, 4 nutriments associés et 23 minéraux & oligo-éléments · Données ANSES / EFSA**

[![Démo](https://img.shields.io/badge/Démo-gunout.github.io%2Fmicronutriments-000091?style=for-the-badge)](https://gunout.github.io/micronutriments/)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-E1000F?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/github/deployments/gunout/micronutriments/github-pages?label=Pages&style=for-the-badge&color=16a34a)](https://github.com/gunout/micronutriments/deployments)
[![Dernier commit](https://img.shields.io/github/last-commit/gunout/micronutriments?style=for-the-badge&color=1212ff)](https://github.com/gunout/micronutriments/commits/main)
[![Taille repo](https://img.shields.io/github/repo-size/gunout/micronutriments?style=for-the-badge)](https://github.com/gunout/micronutriments)
[![Issues](https://img.shields.io/github/issues/gunout/micronutriments?style=for-the-badge&color=E1000F)](https://github.com/gunout/micronutriments/issues)
[![Stars](https://img.shields.io/github/stars/gunout/micronutriments?style=for-the-badge&color=f59e0b)](https://github.com/gunout/micronutriments/stargazers)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![Sans dépendances](https://img.shields.io/badge/Dépendances-0-16a34a?style=flat-square)](package.json)
[![Responsive](https://img.shields.io/badge/Responsive-Oui-000091?style=flat-square)](index.html)
[![ANSES / EFSA](https://img.shields.io/badge/Référentiel-ANSES%20%2F%20EFSA-000091?style=flat-square)](https://www.anses.fr/)

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Démo](#démo)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Installation locale](#installation-locale)
- [Personnalisation](#personnalisation)
- [Contribution](#contribution)
- [Signaler un bug](#signaler-un-bug)
- [Licence](#licence)
- [Remerciements](#remerciements)

---

## Présentation

**Micronutriments — Console Physiologique** est une page web **statique** (100 % front-end) qui rassemble l'ensemble des micronutriments essentiels à la physiologie humaine dans une interface unique et interactive.

Le projet agrège les données de référence de l'**ANSES** (Agence nationale de sécurité sanitaire de l'alimentation) et de l'**EFSA** (Autorité européenne de sécurité des aliments) pour offrir une vision claire et structurée des vitamines, minéraux et oligo-éléments.

Aucune clé API, aucun backend, aucun tracking. Tout tourne dans le navigateur.

Le projet combine :

- un **tableau de bord complet** des 40 micronutriments (13 vitamines, 4 associés, 23 minéraux)
- une **classification par solubilité** (hydrosolubles, liposolubles) et par famille fonctionnelle
- des **fiches synthétiques** avec rôles, AJR, carences et limites de sécurité
- un **comparatif pharmacocinétique** (absorption, stockage, excrétion, toxicité)

---

## Fonctionnalités

### Référentiel des micronutriments

- Vue d'ensemble des 40 micronutriments essentiels
- Classification par famille : hydrosolubles (9), liposolubles (4), minéraux majeurs (7), oligo-éléments (16), nutriments associés (4)
- Tableaux récapitulatifs détaillés (rôle principal, AJR adulte, carence)
- Fiches synthétiques par nutriment (survol pour résumé)

### Analyse physiologique

- Familles fonctionnelles : énergie & métabolisme, sang & oxygène, os & dents, antioxydant, neurologie, immunité
- Comparatif pharmacocinétique par classe (absorption, stockage, excrétion, risque de carence, risque de toxicité)
- Informations sur les carences, apports & AJR, toxicité, interactions

### Interface

- Design épuré et responsive (mobile / tablette / desktop)
- Navigation par onglets : Vue d'ensemble, Classification, Physiologie, Ressources
- Export et analyse intégrés
- Horloge UTC et données en temps réel

---

## Démo

**https://gunout.github.io/micronutriments/**

---

## Architecture

- `index.html` : page unique (HTML + CSS + JS intégrés)
- `LICENSE` : licence MIT
- `README.md` : documentation du projet

---

## Technologies

- **HTML5 / CSS3 / JavaScript** : zéro framework, zéro build, zéro dépendance
- **ANSES** : référentiel des apports nutritionnels
- **EFSA** : valeurs de référence européennes
- **GitHub Pages** : hébergement statique gratuit

---

## Installation locale

    git clone https://github.com/gunout/micronutriments.git
    cd micronutriments
    python3 -m http.server 8000

Puis ouvrir **http://localhost:8000**

**Important** : ne pas ouvrir `index.html` directement en `file://` — le `fetch()` serait bloqué par CORS.

---

## Personnalisation

| Paramètre | Fichier | Description |
|---|---|---|
| `DATA_SOURCE` | index.html | Source des données ANSES / EFSA |
| `DEFAULT_VIEW` | index.html | Vue par défaut (overview, classification, physiologie) |
| `THEME` | index.html | Thème clair / sombre |
| `LANG` | index.html | Langue de l'interface (FR / EN) |

---

## Contribution

Les contributions sont les bienvenues.

1. Fork le projet
2. Créer une branche : `git checkout -b feat/ma-fonctionnalite`
3. Commiter : `git commit -m "feat: ajout de ma fonctionnalité"`
4. Pousser : `git push origin feat/ma-fonctionnalite`
5. Ouvrir une Pull Request

### Convention de commits

- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `docs` : documentation
- `style` : formatage
- `refactor` : refactorisation
- `chore` : maintenance
- `ci` : intégration continue

---

## Signaler un bug

Ouvrir une issue : **https://github.com/gunout/micronutriments/issues**

Merci de préciser :

- Navigateur et version
- Système d'exploitation
- Étapes pour reproduire
- Message d'erreur (console F12)
- Capture d'écran si possible

---

## Licence

Ce projet est sous licence **MIT**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## Remerciements

- **ANSES** : référentiel des apports nutritionnels
- **EFSA** : valeurs de référence européennes
- **Communauté open source**

---

<div align="center">

**Liberté · Égalité · Fraternité**

République Française — Ministère de l'Enseignement supérieur et de la Recherche

**© 2025 · RECHERCHES SANITAIRES · gunout**

</div>

---

<div align="center">

### 🇫🇷 Gunout · 2026

![Made in France](https://img.shields.io/badge/Made_in-France-002395?style=flat-square&labelColor=FFFFFF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjYwMCIgZmlsbD0iIzAwMjM5NSIvPjxyZWN0IHdpZHRoPSI5MDAiIGhlaWdodD0iNDAwIiB5PSIxMDAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjIwMCIgeT0iNDAwIiBmaWxsPSIjZWQyOTM5Ii8+PC9zdmc+)
![GitHub](https://img.shields.io/badge/GitHub-gunout-181717?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/2026-ED2939?style=flat-square&labelColor=FFFFFF)

<sub>© 2026 <strong>Gunout</strong> — Tous droits réservés.</sub>

</div>
