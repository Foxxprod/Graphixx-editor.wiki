# Barres de progression et QR codes

![Barres de progression et QR code](images/stats.png)

## La barre de progression

<img src="images/inspector_progress.png" align="right" alt="Réglages d'une barre" width="300">

Créez-la avec l'outil **Progress Bar** ou **Insert › Progress Bar**.

### La valeur

- **Value** : la valeur, dans la plage **Min** – **Max** (0 – 100 par défaut).
- Depuis CasparCG, avec la key de la barre, trois formes sont acceptées :
  - `65` : une valeur ;
  - `65%` : un pourcentage de la plage ;
  - `12/20` : une fraction (ici 60 %).
- **Transition** et **Easing** : à chaque nouvelle valeur, la barre **glisse** de l'ancienne valeur à la nouvelle.
- **Reveal** (animable) : multiplie l'affichage de 0 à 100 %. Mettez deux keyframes *Reveal* 0 → 100 % dans la timeline `in` : la barre pousse jusqu'à la valeur reçue, quelle qu'elle soit.

### Le style

- **Direction** : gauche → droite, droite → gauche, bas → haut, haut → bas, ou depuis le centre.
- **Style** :
  - `bar` : une barre pleine ;
  - `segments` : *Segments* cases séparées de *Gap* pixels ;
  - `ring` : un anneau, avec *Ring width*, *Ring start* et *Round caps*.
- **Track** : la couleur du fond de la barre.
- **Radius** : les coins arrondis.
- **Inset** : la marge entre le fond et le remplissage.
- **Border** : un contour.
- **Fill** : couleur unie ou dégradé (le dégradé reste fixe pendant que la barre grandit).

### L'étiquette

Section **Label** : affiche le **pourcentage** ou la **valeur** (*Shows*). L'étiquette compte en même temps que la barre bouge. Elle peut être placée :
- au **centre** ;
- **juste avant le bout** de la barre (*head-inside*) ;
- **juste après** (*head-outside*).

Préfixe, suffixe, décimales, police, taille et couleur se règlent aussi.

<br clear="right">

> **Exemple : le pourcentage de premières balles.** Max = 100, suffixe `%`, étiquette *head-inside*. CasparCG envoie `{"_st2p1": "68"}` et la barre glisse jusqu'à 68 % en affichant « 68% ».

## Le QR code

Créez-le avec l'outil **QR Code** ou **Insert › QR Code**.

- **Content** : l'URL ou le texte encodé. Avec une key, CasparCG peut envoyer une autre URL pendant le direct.
- **Correction** :
  - `L` donne le code le plus simple ;
  - `H` donne le plus robuste, utile si un logo recouvre une partie du code ou si l'image est petite.
- **Color**, **Background** : les couleurs. Gardez un bon contraste, foncé sur clair, pour que tous les téléphones le lisent.
- **Margin** : la marge blanche autour du code (2 modules recommandés).
- **Modules** : carrés ou ronds. Les trois repères des coins restent carrés pour la lecture.

Le QR code est généré par Graphixx lui-même, sans service en ligne. L'éditeur et le template dessinent exactement le même code.
