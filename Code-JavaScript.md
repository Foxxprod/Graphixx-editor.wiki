# Le code JavaScript

Graphixx couvre l'essentiel sans programmation. Pour les cas particuliers (logique de score, formatage, comportements conditionnels), vous pouvez ajouter du **JavaScript**, exécuté dans le template.

![Le panneau Code](images/code.png)

## Où écrire le code

| Emplacement | Quand il s'exécute | `this` |
|---|---|---|
| **Global Script** (Code › Global Script) | Au chargement du template | — |
| **Composition Action** (Code › Composition Action) | Au chargement de la composition, avant la lecture | la composition |
| **Frame Action** (Code › Add Frame Action at Playhead) | Quand la lecture passe sur l'image | la composition |
| **Invoke Function** (Code › Add Invoke Function) | Sur `CG INVOKE` | la composition |

Le panneau Code indique toujours sur quelle composition et quelle timeline vous travaillez.

## L'éditeur

- Coloration syntaxique et vérification des parenthèses.
- **Autocomplétion** de l'API : `graphixx.`, `gfx.`, les méthodes des éléments…
- **Ctrl+F** : rechercher.
- **F1** sur un mot : ouvre sa documentation.

## L'API en bref

Le code s'adresse au template par l'objet **`graphixx`** (alias `loopic`, pour les templates existants) et par **`gfx`** :

```js
// Composition Action : réagir à une donnée avant de l'afficher
const points = this.findElementByKey("_pts1");

graphixx.useOnUpdate("_pts1", (key, value, next) => {
  points.set("fill", value === "AD" ? "#ffffffff" : "#0d1b2eff");   // "AD" en blanc
  next();                                                            // puis le remplissage normal
});

graphixx.useOnPlay((next) => {
  // préparer l'entrée…
  next();                                                            // puis la timeline "in"
});
```

Quelques fonctions utiles :

| | |
|---|---|
| `this.findElementByKey("_nom")` | trouver un élément par sa key |
| `el.setText("…")`, `el.set("x", 960)`, `el.get("opacity")` | lire / modifier un élément |
| `el.animateTo({x: 1200}, 25, "ease-out")` | animation libre, hors timeline |
| `el.setFlag("ESP")`, `el.setValue("62%")` | drapeau, barre de progression |
| `gfx.setData("score", 75)` | donner une valeur à une key, comme CasparCG (éléments et liens de données) |
| `graphixx.useOnUpdate / useOnPlay / useOnStop` | intercepter les commandes |
| `this.playTimeline("flash")`, `this.goToAndPlay(0)` | contrôler les timelines |

## La documentation complète

**Help › API Documentation** ouvre la référence complète de l'API, en français, avec des exemples et une recherche. Elle explique le cycle de vie d'un template, les commandes CasparCG et les pièges courants.

![L'aide intégrée](images/help.png)

> **Compatibilité** : le code s'exécute dans le Chromium de votre serveur CasparCG (version 63 pour CasparCG 2.3). Le [Project Check](Apercu-et-verification#project-check) signale les fonctions JavaScript trop récentes pour votre serveur.
