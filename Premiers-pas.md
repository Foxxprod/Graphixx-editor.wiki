# Premiers pas : un bandeau nom/titre en 10 minutes

Ce tutoriel crée un bandeau nom/titre animé, rempli par CasparCG.

![Le bandeau terminé](images/lower_third.png)

## 1. Créer le projet

**File › New** crée un projet avec une composition `root` de 1920×1080 à 50 images/s. Pour la renommer et la régler, cliquez sur son nom en haut du panneau **Layers** : l'**Inspector** affiche alors les réglages de la composition.

![Réglages de la composition](images/comp_settings.png)

Pour juger du rendu en situation, choisissez un fond de démonstration (stade, court de tennis, mire…) avec **View › Demo Background**. Ce fond n'est jamais exporté.

## 2. Écrire le nom

1. Prenez l'outil **Text** (touche `T`), cliquez sur le canvas, tapez `CAMILLE MARTIN`.
2. Dans l'Inspector, section **Text**, choisissez la police, la taille et la graisse.
3. Toujours dans l'Inspector, donnez-lui la **Key** `_name`. C'est le nom du champ que CasparCG remplira.
4. Créez de la même façon un second texte pour la fonction, avec la key `_title`.

> Une key commence souvent par `_` par convention, mais ce n'est pas obligatoire.

## 3. Un fond qui suit la longueur du nom

1. Prenez l'outil **Rectangle** (touche `M`) et dessinez un fond derrière le nom.
2. Sélectionnez **le rectangle et le texte** (Ctrl+clic), puis **Layer › Use as Text Background**. La largeur du fond suit maintenant celle du texte. Le réglage *Offset* ajoute une marge, et l'ancrage suit l'alignement du texte.

Un nom court ou très long reste toujours bien habillé. Voir [Le texte](Le-texte#un-fond-qui-suit-le-texte).

## 4. Animer l'entrée

La timeline **`in`** est l'animation d'entrée.

1. Placez la tête de lecture à l'image 0, sélectionnez le fond, réglez **Scale X** à 0 % et cliquez sur le losange ◇ à côté du réglage : une keyframe est posée.
2. Allez à l'image 16, réglez **Scale X** à 100 % : une seconde keyframe apparaît.
3. Faites de même avec l'**Opacity** des textes, en décalant de quelques images.
4. Pour la douceur, sélectionnez les keyframes, puis **Animation › Easing…**, ou ouvrez l'éditeur de courbes.

La timeline **`out`** contient l'animation de sortie, jouée par CasparCG au `STOP`. Voir [Animer](Animer).

## 5. Tester

Ouvrez **File › Preview** (F5). L'aperçu joue le vrai template dans Chromium. Dans le tableau **Key · Value**, tapez une valeur pour `_name` et `_title`, puis cliquez sur **UPDATE** et **PLAY**.

![L'aperçu](images/preview.png)

## 6. Exporter et diffuser

1. **File › Export HTML Template…**, puis enregistrez `bandeau.html` dans le dossier `templates` de CasparCG.
2. Dans CasparCG :

```
CG 1-20 ADD 1 "bandeau" 1 "{\"_name\":\"CAMILLE MARTIN\",\"_title\":\"Head coach\"}"
CG 1-20 STOP 1
```

C'est tout. Pour aller plus loin, voyez **[Piloter avec CasparCG](Piloter-avec-CasparCG)**.
