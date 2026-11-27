# Portfolio Management

## Objectif

Construire une **application de gestion de portefeuille titres pour investisseur particulier multi-comptes** :

- suivi des positions et de la trésorerie, par compte titre et par courtier ;
- saisie des transactions et de leurs jambes comptables (partie double) ;
- réconciliation avec les relevés brokers ;
- univers d'investissement autorisé (titres négociables, titres suivis, indices) ;
- analyse de performance contre une référence et gestion du risque ;
- référentiels réglementaires (MIC ISO 10383, places, calendriers, retenues à la source, pays).

La démarche : **porter les prototypes HTML de `src/*.dc.html` en une SPA Angular + Angular Material**
(`src/angular/`), servie par une **API ASP.NET Core** (`src/api/`) qui implémente un **contrat OpenAPI
écrit à la main** (`src/angular/openapi/openapi.yaml`).

Les prototypes sont des **références de conception haute fidélité** (couleurs, typographie, espacements,
libellés définitifs), pas du code à reprendre : ils imitent Material en CSS, l'application doit
**instancier les vrais composants** `@angular/material`. Leurs jeux de données sont fictifs mais leurs
**structures sont normatives** (modèle de données attendu).

## Ce qui reste à faire

- servir côté API les chemins du contrat encore absents (comptes, positions, transactions, places, cours,
  calendriers) — seul `/securities` est implémenté de bout en bout ; le bouchon Prism couvre le reste ;
- brancher les référentiels JS (`mic-registry.js`, `places-service.js`, `withholding-rates.js`,
  `securities-singleton.js`, `annexe-data.js`) sur des services et des sources réelles ;
- définir la construction de la référence de performance (aujourd'hui composite 60/40 en dur) ;
- relier les rôles et permissions à une authentification (seul un administrateur édite une transaction
  du registre).

## Organisation

| Dossier | Contenu |
|---|---|
| `src/*.dc.html`, `src/*.js` | prototypes d'écrans et services de données de référence |
| `src/README.md`, `src/ECRANS.md` | passation : écrans, jetons de conception, modèle de données, points de vigilance |
| `src/_ds/` | design system Modernist |
| `src/angular/` | SPA Angular v22 (standalone, signaux, zoneless, SSR/prérendu) |
| `src/angular/src/app/pages/` | un dossier par écran routé |
| `src/angular/src/app/domain/` | modèle, stores et services métier |
| `src/angular/src/app/shell/` | coque (menu latéral, thème, langue, préférences) |
| `src/angular/src/app/ui/` | composants partagés |
| `src/angular/openapi/openapi.yaml` | contrat d'API, source de vérité |
| `src/api/` | API .NET (Api / Domain / Infrastructure), servie sous `/v1` |
| `docs/` | documents de conception autonomes |

## Commandes (depuis `src/angular/`)

```bash
npm start            # ng serve
npm run api          # API .NET sur http://localhost:8080 (Swagger : /swagger)
npm run mock         # bouchon Prism du contrat sur :4010
npm run start:mock   # ng serve branché sur le bouchon
npm run api:lint     # validation du contrat
```

## Conventions de travail

- **Répondre en français**, comptes rendus compris.
- **Rester dans ce dépôt** : ne pas explorer ni modifier les dépôts voisins (PMS, etc.).
- **Tests, build de contrôle et parcours navigateur seulement sur demande explicite.**
- Material par défaut, restylé par jetons ; seul `pm-search` reste un composant maison.
- Le DOM interne de Material ne se vise qu'avec `::ng-deep`.
- Tout changement visuel se vérifie en thème **clair et sombre** ; les dialogues Material montent hors de
  la coque et doivent porter leurs propres jetons et leur `data-theme`.
- Les champs ne débordent jamais de leur carte (`min-width: 0` sur chaque maillon).
- Le contrat OpenAPI précède le code : on le modifie d'abord, l'API et le front s'y conforment.
