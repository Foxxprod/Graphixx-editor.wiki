# Les éléments

Tous les éléments se créent depuis la barre d'outils de gauche ou le menu **Insert**. Tous partagent les réglages de **Transform** (position, taille, ancrage, échelle, rotation, inclinaison) et d'**Appearance** (opacité, mode de fusion). Ils acceptent aussi les **filtres** et l'**ombre**.

## Texte

Le texte s'adapte aux données reçues : il peut se compresser, passer à la ligne ou défiler. Tout est décrit dans **[Le texte](Le-texte)**.

## Formes

| Forme | Particularités |
|---|---|
| **Rectangle** | Coins arrondis réglables un par un |
| **Ellipse** | Arc partiel (début / fin) en camembert ou ouvert : jauges, minuteurs circulaires |
| **Path** | Tracé à la plume, nœuds modifiables, morphing entre deux formes par keyframes |
| **Line** | Trait avec extrémités et pointillés |

Chaque forme a un **remplissage** (couleur unie, dégradé linéaire ou radial) et un **contour** (épaisseur, pointillés, extrémités, jonctions). Une forme peut aussi servir de **masque** : voir [Masques et effets](Masques-et-effets).

**Fond qui suit un texte** : un rectangle, une ellipse ou une image peut prendre la largeur d'un texte, plus un décalage. Voir [Le texte](Le-texte#un-fond-qui-suit-le-texte).

## Images et médias

| Élément | Usage |
|---|---|
| **Image** | PNG, JPG, WebP, GIF, SVG, intégrés au projet. Teinte, recadrage, reflet *Shine* |
| **Image Sequence** | Un dossier d'images numérotées, jouées comme une vidéo (avec transparence) |
| **Video** | WebM ou MP4 synchronisés à la timeline |
| **Lottie** | Animations JSON exportées d'After Effects |
| **Image Loader** | Une image choisie **pendant le direct** : URL envoyée par CasparCG, ou code d'un jeu d'images |

### L'Image Loader

L'Image Loader affiche l'image dont CasparCG envoie l'adresse ou le code. Ses réglages :
- **Source** : l'image par défaut ;
- **Image set** : un jeu d'images (logos, drapeaux personnalisés…) dans lequel le code envoyé choisit l'image ;
- **Placeholder** : l'image affichée si rien n'est reçu ;
- **Editor preview** : une image de test **visible seulement dans l'éditeur**, pour régler les effets et le cadrage. Elle n'est jamais exportée.

## Éléments spéciaux

| Élément | Voir |
|---|---|
| **Flag** | Drapeau d'un pays par son code CIO, en rectangle, carré ou rond. Voir **[Drapeaux](Drapeaux)** |
| **Progress Bar** | Barre, segments ou anneau, animés quand la valeur change. Voir **[Barres de progression et QR codes](Barres-de-progression-et-QR-codes)** |
| **QR Code** | Généré dans Graphixx, contenu modifiable depuis CasparCG |

![Statistiques avec drapeaux, barres et QR code](images/stats.png)

## Regrouper et réutiliser

- **Group** (`Ctrl+G`) : déplace, anime et masque plusieurs éléments ensemble.
- **Composition** : place une autre composition du projet comme un élément. C'est idéal pour un bloc réutilisé (une ligne de classement, la carte d'un joueur) : modifiez l'original, toutes ses utilisations suivent.
- **Layer › Pre-compose** (`Ctrl+Shift+C`) : transforme la sélection en une nouvelle composition.

Une composition imbriquée suit par défaut la timeline de son parent. Avec l'option **Detached**, elle joue sa propre timeline.
