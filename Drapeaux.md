# Drapeaux

Graphixx est livré avec les **drapeaux des 206 comités nationaux olympiques**, nommés par leur **code CIO** : `FRA`, `GER`, `SUI`, `NED`, `RSA`, `KOS`… Ils sont disponibles dans tous les projets, sans import.

## L'onglet Flags

<img src="images/assets_flags.png" align="right" alt="L'onglet Flags" width="280">

Dans **Assets › Flags** :
- **glissez un drapeau sur le canvas** pour créer un élément Flag ;
- **glissez-le sur un élément Flag** existant pour changer son pays ;
- **double-cliquez** pour l'appliquer aux éléments Flag sélectionnés ;
- survolez un drapeau pour voir le nom du pays.

<br clear="right">

## L'élément Flag

<img src="images/inspector_flag.png" align="right" alt="Réglages d'un drapeau" width="300">

Créez-le avec l'outil **Flag** de la barre de gauche, ou depuis l'onglet Flags.

- **Country** : le code CIO. La liste montre chaque drapeau et le nom du pays ; vous pouvez aussi taper le code.
- **Shape** :
  - `rectangle` : le drapeau entier au format 4:3, **toujours aux bonnes proportions** quelle que soit la taille du cadre ;
  - `square` et `circle` : une version carrée **dessinée pour**, pas un rectangle recadré.
- **Fit** (rectangle) : `contain` garde le drapeau entier, `cover` remplit le cadre en recadrant.
- **Radius** : arrondit les coins.
- **Border** et **Border W** : un contour de la couleur et de l'épaisseur de votre choix, qui suit la forme.
- **Flag set** : un jeu d'images du projet qui **remplace** des drapeaux (voir plus bas).

<br clear="right">

## Changer le drapeau depuis CasparCG

Donnez une **Key** à l'élément Flag, par exemple `_flag1`, puis envoyez le code :

```
CG 1-20 UPDATE 1 "{\"_flag1\":\"ESP\"}"
```

- La casse est ignorée : `esp` fonctionne.
- **Un code inconnu ou vide n'affiche aucun drapeau** à l'antenne.
- Dans l'éditeur, un cadre gris en pointillés avec le code (« XYZ ? ») indique l'emplacement. Ce repère n'est jamais exporté.

## Ce que contient le template

- Un Flag **avec key** intègre tous les drapeaux de sa forme (environ 2 Mo), puisque n'importe quel pays peut arriver.
- Un Flag **sans key** n'intègre que son propre drapeau.

## Vos propres drapeaux : les jeux d'images

Pour un drapeau particulier, comme le drapeau olympique de *Chinese Taipei* ou celui d'un club ou d'une région :

1. Préparez un dossier avec une image par code : `TPE.png`, `BRE.svg`…
2. Dans **Assets**, utilisez le bouton drapeau **Import image set folder**.
3. Choisissez ce jeu dans le réglage **Flag set** de l'élément Flag.

Les codes présents dans votre jeu remplacent les drapeaux fournis ; les autres codes utilisent les drapeaux intégrés.

Un jeu d'images fonctionne aussi avec l'**Image Loader**, pour des logos d'équipes par exemple : CasparCG envoie le code et l'image correspondante s'affiche.

---

*Dessins des drapeaux : [flag-icons](https://github.com/lipis/flag-icons), licence MIT.*
