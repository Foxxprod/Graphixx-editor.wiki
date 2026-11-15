# L'interface

![Vue d'ensemble](images/editor.png)

## Les zones de l'écran

| Zone | Rôle |
|---|---|
| **Barre d'outils de gauche** | Les outils de sélection, de transformation et de création |
| **Layers** | Les calques de la composition ouverte, du haut (devant) vers le bas (derrière) |
| **Compositions** | Tous les graphiques du projet, rangés en dossiers |
| **Assets** | Images, polices, médias, couleurs, dégradés et drapeaux du projet |
| **Canvas** | La zone de travail, avec règles, guides, grille et zones de sécurité |
| **Inspector** | Tous les réglages de l'élément sélectionné (ou de la composition) |
| **Timeline** | Les animations : timelines, keyframes, marqueurs, actions |
| **Code** | Les scripts JavaScript du projet |
| **Preview** | Le template joué dans Chromium, comme dans CasparCG |

Tous les panneaux se déplacent par leur titre, se détachent dans une fenêtre et se regroupent en onglets. **View › Save Workspace** mémorise votre disposition, et **View › Reset Layout** revient à la disposition d'origine.

## La barre d'outils

<img src="images/tools.png" align="right" alt="La barre d'outils" height="560">

De haut en bas :

- **Select** (`V`), **Hand** (`H`), **Zoom** (`Z`)
- **Rotate** (`R`), **Scale** (`S`), **Anchor Point** (`Y`) : la rotation, l'échelle et le point d'ancrage à la souris
- **Text** (`T`), **Rectangle** (`M`), **Ellipse** (`E`), **Pen** (`P`), **Line** (`N`)
- **Image** (`I`), **Image Loader**, **Composition** (`C`), **Group**, **Mask** (`Q`)
- **Flag**, **Progress Bar**, **QR Code** : un cliquer-glisser dessine l'élément à la taille voulue
- **Image Sequence**, **Video**, **Lottie** : insèrent le dernier média importé de ce type
- **Eyedropper** (`D`) : pipette de couleur

Le curseur change selon l'outil actif.

Avec l'outil de sélection :
- un clic sur un élément d'un groupe sélectionne le **groupe** ;
- **Ctrl+clic** sélectionne l'élément dans le groupe ;
- un élément déjà sélectionné se déplace directement, même s'il est dans un groupe.

<br clear="right">

## Le panneau Layers

Chaque ligne montre l'icône du type d'élément, son nom et sa key. Des icônes signalent les masques :

- l'icône orange désigne une forme qui **sert de masque** ;
- l'icône bleue désigne un calque **auquel un masque est appliqué** ;
- l'icône d'inversion indique que le masque est **inversé**.

![Le panneau Layers](images/layers_masks.png)

La petite clé jaune signale un élément qui a une key. Les icônes œil et cadenas affichent / masquent et verrouillent un calque. Un clic droit ouvre les commandes : grouper, masquer, couleur d'étiquette, etc.

## L'Inspector

L'Inspector présente les réglages par sections repliables. Un clic sur l'en-tête replie ou déplie une section.

- **Les champs numériques se règlent à la souris** : cliquez-glissez sur le nom du réglage ou dans le champ. **Maj** va 10 fois plus vite, **Ctrl** 10 fois plus lentement.
- **Le losange ◇** pose ou retire une keyframe. Les réglages qui ne s'animent pas n'en ont pas.
- **Glisser-déposer** : une couleur, un dégradé, une image ou une police du panneau Assets se dépose directement sur le champ correspondant.
- **Clic droit sur le nom d'un réglage** : *Link to data key*, pour le piloter depuis CasparCG. Voir [Liens de données](Liens-de-donnees).

## Le canvas

- **Molette** : zoom. **Clic du milieu** ou **Espace + glisser** : se déplacer.
- **Ctrl+0** : ajuster à la fenêtre. **Ctrl+1** : 100 %.
- **View** :
  - règles, guides (à tirer depuis les règles), grille et magnétisme (**Snap**) ;
  - **Safe Zones** ;
  - **Bounding Boxes** : affiche le cadre de tous les éléments ;
  - **Mask Outlines** ;
  - **Demo Background**.
- **Glisser-déposer depuis l'Explorateur** : une image ou une police déposée sur le canvas est importée puis placée.
