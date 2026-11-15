# Liens de données

Les keys remplissent le contenu principal d'un élément : le texte, l'image, le drapeau, la valeur d'une barre. Les **liens de données** vont plus loin : **n'importe quel réglage** de n'importe quel élément peut suivre une donnée envoyée par CasparCG.

Quelques exemples :
- la **couleur** d'un fond suit la couleur de l'équipe (`teamColor`) ;
- la **largeur** d'une barre suit un score (`score`) ;
- la **position** de l'indicateur de service suit le serveur (`serve` = 1 ou 2) ;
- l'**opacité** d'un bandeau « LIVE » suit un interrupteur (`live` = `true` / `false`).

## Créer un lien

1. Sélectionnez l'élément.
2. **Clic droit sur le nom du réglage** dans l'Inspector (ou sur son losange), puis **Link to data key (CasparCG)…**.
3. Réglez le lien :

![La fenêtre de liaison](images/data_link.png)

- **Key** : le nom de la donnée. La liste propose les keys déjà utilisées dans le projet.
- **Multiply** et **Add** (réglages numériques) : `valeur = donnée × Multiply + Add`.
- **Transition** et **Easing** (nombres et couleurs) : la valeur glisse au lieu de sauter.

## Repérer les réglages liés

Un réglage lié a son **nom en bleu** et une **icône de lien** après sa valeur. Survolez-la pour voir la key et le calcul. Un clic modifie le lien, un clic droit le supprime.

![Un réglage lié](images/inspector_link.png)

## Exemple : l'indicateur de service

Dans la démo de tennis, le point jaune de service est sur la ligne du joueur 1 (y = 92) ou du joueur 2 (y = 157). Le réglage **Y** du point est lié à la key `serve` avec Multiply = 65 et Add = 27 :

- `serve = 1` → 1 × 65 + 27 = **92** (joueur 1) ;
- `serve = 2` → 2 × 65 + 27 = **157** (joueur 2).

Avec une transition de 0,3 s, le point glisse d'une ligne à l'autre :

```
CG 1-20 UPDATE 1 "{\"serve\":\"2\"}"
```

## Conversions

| Type de réglage | Donnée acceptée |
|---|---|
| Nombre | `42`, `3.5`, `3,5`. Une valeur non numérique est ignorée |
| Case à cocher | `true`, `1`, `yes`, `on` = cochée ; `false`, `0`, `no`, `off`, vide = décochée |
| Couleur | `#rrggbb` ou `#rrggbbaa` |
| Texte, liste | la valeur telle quelle |

## Bon à savoir

- **Une key peut piloter plusieurs réglages**, sur plusieurs éléments à la fois.
- Une key peut à la fois remplir un élément (sa key) et piloter des réglages liés.
- Si le réglage est **animé par des keyframes** dans la timeline en cours, les keyframes restent prioritaires.
- Les keys liées apparaissent dans la définition des champs (GDD / SPX) du template.
- En JavaScript, `gfx.setData("score", 75)` donne une valeur à une key comme si CasparCG l'avait envoyée. Voir [Le code JavaScript](Code-JavaScript).
