# Importer et exporter

## Exporter un template

<img src="images/export_dialog.png" align="right" alt="La fenêtre d'export" width="300">

**File › Export HTML Template…** (`Ctrl+E`) :

- **Composition** : le graphique à exporter, n'importe laquelle du projet.
- **Format** :
  - **Single HTML file** (recommandé) : un seul fichier qui contient tout ;
  - **HTML + asset folder** : les images à part, dans un dossier.
- **Write .gdd.json** : écrit aussi la définition des champs dans un fichier séparé.
- **Embed SPX definition** : intègre la définition pour SPX.
- **Scale to window size** : le template s'adapte à la taille de la fenêtre du navigateur.

<br clear="right">

### Exporter tous les templates

**File › Export All Templates (no sub-compositions)…** écrit chaque template dans un dossier, par exemple directement le dossier `templates` de CasparCG. Les sous-compositions sont intégrées aux templates qui les utilisent.

### Le poids d'un template

Un template contient le moteur, les polices, les images et les drapeaux utilisés. Quelques conseils pour le garder léger :
- préférez le **SVG** ou le **WebP** au PNG pour les grandes images ;
- n'intégrez que les **graisses de police** réellement utilisées ;
- un élément **Flag avec key** intègre tous les drapeaux de sa forme (environ 2 Mo).

## Importer

### Fichiers Photoshop (PSD)

**File › Import Photoshop File (PSD)…** transforme une maquette en éléments Graphixx :
- chaque calque devient une image, à sa place ;
- les **groupes** deviennent des groupes ;
- les **calques de texte** deviennent des textes **modifiables** (police, taille, couleur, alignement) ;
- les **masques de calque** et les **modes de fusion** sont repris.

Vous choisissez les calques à importer et la composition de destination.

### Projets et templates existants

**File › Import Source Project / Template…** ouvre :
- les projets **`.loo`** ;
- les **templates HTML** déjà exportés.

Un **rapport d'import** liste ce qui a été converti, ce qui a été approché et ce qui n'est pas pris en charge. Le code JavaScript des templates existants continue de fonctionner grâce à l'API compatible (`loopic.` et `graphixx.` désignent le même objet).

### Médias

**File › Import Assets…** importe tout ce qu'il faut, ou glissez simplement depuis l'Explorateur :
- images (PNG, JPG, WebP, GIF, SVG) ;
- polices (TTF, OTF, WOFF, WOFF2) ;
- vidéos (WebM, MP4) ;
- animations Lottie (JSON).

Un dossier d'images s'importe comme **séquence d'images**, ou comme **jeu d'images** (bouton drapeau du panneau Assets).
