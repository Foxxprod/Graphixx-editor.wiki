# Masques et effets

## Les masques

Un masque limite la zone visible d'un élément (ou d'un groupe entier) à la surface d'une forme : rectangle, ellipse ou tracé.

![Un masque de révélation aux bords adoucis](images/mask_reveal.png)

### Créer un masque

- **Layer › Add Rectangle Mask** / **Add Ellipse Mask** : crée la forme et l'applique aux éléments sélectionnés.
- **Layer › Use Selected Shape as Mask** : sélectionnez la forme en dernier ; elle masque les autres éléments sélectionnés.
- Ou, dans l'Inspector, section **Layer**, choisissez la forme dans **Mask**.

La forme masque n'est pas affichée. Elle apparaît en pointillés sur le canvas (**View › Mask Outlines**). Elle se sélectionne en cliquant dedans quand elle est déjà sélectionnée, ou sur son contour, et se déplace comme tout élément. **Animez-la** (position, échelle…) pour créer des révélations : un masque dont le *Scale X* passe de 0 à 100 % fait apparaître un texte de gauche à droite.

<img src="images/layers_masks.png" alt="Icônes des masques dans Layers" width="280">

Dans le panneau Layers :
- l'icône **orange** signale une forme masque ;
- l'icône **bleue** signale un calque masqué ;
- l'icône **d'inversion** indique un masque inversé.

### Inverser

- La case **Invert (hide inside)** de la section **Layer** cache l'élément *à l'intérieur* de la forme au lieu de le révéler.
- **Layer › Invert Mask** fait la même chose depuis le menu. Si la forme masque est sélectionnée, tous les éléments qu'elle masque sont inversés.

### Bords adoucis

<img src="images/inspector_mask.png" align="right" alt="Réglages Mask edge" width="300">

Dans la section **Mask edge** de la forme masque :
- **Mask feather** : la largeur du dégradé d'opacité sur le bord (0 = bord net) ;
- **Mask expand** : agrandit (valeur positive) ou rétrécit (valeur négative) la zone masquée avant l'adoucissement.

Ces deux réglages s'animent.

> Sur un **groupe** masqué, l'éditeur affiche pour l'instant un bord net. Le template exporté, lui, applique bien le bord adouci.

<br clear="right">

## Les filtres

Section **Filters** :
- **Blur** : flou ;
- **Brightness**, **Contrast**, **Saturate** : luminosité, contraste, saturation ;
- **Grayscale**, **Sepia**, **Invert** : niveaux de gris, sépia, négatif ;
- **Hue** : rotation de la teinte.

Tous s'animent, et l'éditeur les affiche exactement comme le template. Par exemple, un flou qui passe de 20 à 0 px pendant l'entrée donne un effet de mise au point.

## L'ombre portée

Section **Shadow** : couleur (avec transparence), décalage X / Y et flou. L'ombre suit la forme réelle de l'élément, transparence comprise : un logo PNG a une ombre de sa silhouette, pas de son rectangle.

## Le reflet *Shine*

<img src="images/inspector_shine.png" align="right" alt="Réglages du Shine" width="300">

Le **Shine** fait passer un reflet lumineux sur les parties visibles d'une image (logo, trophée…), jamais sur la transparence. Il se trouve dans la section **Shine** des images, séquences et Image Loaders :

- **Shine progress** : la position du reflet, de 0 à 100 %. Animez-le pour le faire passer.
- **Shine angle** : l'inclinaison.
- **Shine width** et **Shine softness** : la largeur et la douceur de la bande.
- **Shine intensity**, **Shine color** et **Shine blend** : la force, la couleur et le mode de fusion du reflet.

<br clear="right">

## Les modes de fusion

**Appearance › Blend** propose `multiply`, `screen`, `overlay`, `soft-light`, `difference`, etc. Ils servent par exemple à fondre une texture dans un fond.
