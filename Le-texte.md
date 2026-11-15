# Le texte

<img src="images/inspector_text.png" align="right" alt="Les réglages du texte" width="300">

## Typographie

Dans la section **Text** de l'Inspector :

- **Content** : le texte par défaut, remplacé par les données de CasparCG si l'élément a une key.
- **Font** : la liste montre chaque police dans son propre style. Les polices du projet apparaissent en tête. Vous pouvez aussi glisser une police depuis **Assets › Fonts**.
- **Size**, **Weight** (de 100 à 900), **Style** (italique).
- **Tracking** (espacement des lettres) et **Leading** (interligne).
- **Align H** (gauche, centre, droite, justifié) et **Align V** (haut, centre, bas).
- **Case** : majuscules, minuscules, première lettre en capitale. Les données sont transformées automatiquement.

Le texte peut aussi avoir un **remplissage en dégradé**, un **contour**, une **ombre de texte** et une **boîte de fond** (*Box*).

> **Les polices à l'antenne** : une police installée sur votre ordinateur ne l'est pas forcément sur le serveur CasparCG. Graphixx intègre automatiquement les polices installées utilisées par vos textes (**File › Embed Missing Fonts**, et réglage dans **Preferences › Fonts**). Le [Project Check](Apercu-et-verification#project-check) signale celles qui manquent.

<br clear="right">

## Mise en page : les trois modes

Section **Layout** :

| Mode | Comportement | Usage typique |
|---|---|---|
| *(aucune case)* | Une ligne, largeur fixe. Le texte trop long dépasse | Titres courts maîtrisés |
| **Squeeze** | Une ligne. Si le texte dépasse, il est **compressé horizontalement** pour tenir dans la boîte | Noms de joueurs, d'équipes |
| **Multiline** | Retour à la ligne automatique dans la largeur de la boîte | Citations, textes longs |
| **Auto width** | La boîte prend la largeur du texte | Textes associés à un fond qui les suit |

## Un fond qui suit le texte

Pour qu'un rectangle (ou une ellipse, une image) prenne la largeur d'un texte :

1. Sélectionnez **le texte et son ou ses fonds**, dans n'importe quel ordre.
2. Choisissez **Layer › Use as Text Background**.

Dans la section **Text fit** du fond :
- **Width of** : le texte suivi ;
- **Offset** : la marge ajoutée à la largeur du texte ;
- **Pivot = align** : le fond s'étire depuis le côté de l'alignement du texte (vers la droite pour un texte aligné à gauche, des deux côtés s'il est centré).

Le fond s'adapte dans l'éditeur comme à l'antenne, à chaque nouvelle donnée.

![Fond qui suit le nom](images/lower_third.png)

## Ticker (texte défilant)

Section **Ticker** :
- **Mode** : `left`, `right`, `up` ou `down` (direction du défilement) ;
- **Speed** : la vitesse en pixels par seconde ;
- **Gap** : l'espace avant la répétition du texte.

Le texte défile en boucle, dans l'éditeur comme dans le template.
