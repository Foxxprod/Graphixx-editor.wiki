# Animer

![La timeline](images/timeline.png)

## Les keyframes

Tout réglage marqué d'un losange ◇ dans l'Inspector peut être animé.

1. Placez la tête de lecture sur une image.
2. Cliquez sur le losange ◇ du réglage : il devient plein ◆ et une keyframe est posée avec la valeur actuelle.
3. Changez d'image et modifiez la valeur : la keyframe se crée toute seule dès que le réglage est déjà animé.

Avec **Auto-key** (`Shift+K`), chaque modification pose une keyframe. Pour une animation rapide de position, d'échelle et de rotation, `K` pose une keyframe de transformation complète.

Dans la timeline :
- glissez les keyframes pour les déplacer, et tracez un rectangle pour en sélectionner plusieurs ;
- **`J` / `L`** passent à la keyframe précédente / suivante ;
- **Espace** lance ou met en pause la lecture.

> 🔴 **Keyframe rouge** : une keyframe placée hors de la plage où l'élément est visible (*In / Out*, section **Layer**) s'affiche en rouge. Survolez-la pour savoir pourquoi. C'est souvent la cause d'un élément qui « apparaît d'un coup ».

### Copier-coller

- **Ctrl+C / Ctrl+V** copie des éléments. Si ces éléments ont des keyframes, Graphixx demande s'il faut les coller avec.
- **Ctrl+Shift+V** colle sans les keyframes.

## L'easing

L'easing règle l'accélération entre deux keyframes. Sélectionnez des keyframes, puis **Animation › Easing…** : choisissez un préréglage (*ease-out*, *ease-in-out*, *out-expo*, *out-back* avec un léger dépassement…), ou dessinez la courbe.

## L'éditeur de courbes

Le bouton **Graph Editor** de la timeline (`Shift+F3`) affiche les courbes de valeur des réglages animés. Vous pouvez :
- déplacer les keyframes en temps et en valeur ;
- tirer les **poignées de Bézier** pour sculpter l'accélération ;
- zoomer avec la molette (valeur) ou Ctrl+molette (temps).

![L'éditeur de courbes](images/lower_third.png)

## Plusieurs timelines par composition

Chaque composition a plusieurs **timelines nommées**, choisies dans la liste en haut à gauche de la timeline :

| Timeline | Rôle habituel |
|---|---|
| `in` | L'entrée, jouée par `PLAY` |
| `out` | La sortie, jouée par `STOP` |
| `update` | Une animation jouée à chaque `UPDATE` (par exemple un flash sur le score) |
| `next` | L'étape suivante, jouée par `NEXT` |
| *les vôtres* | Déclenchées par `CG INVOKE` ou par le code |

Pour chaque timeline, vous réglez la durée et le comportement à la dernière image :
- `hold` : garder la dernière image ;
- `hide` : masquer le graphique ;
- `loop` : boucler ;
- `reset` : revenir au début.

Les valeurs atteintes à la fin d'une timeline sont conservées quand la suivante commence : la sortie part bien de l'état de l'entrée.

Le lien entre les commandes CasparCG et les timelines se règle dans la section **Playout** des réglages de la composition. Voir [Piloter avec CasparCG](Piloter-avec-CasparCG#entrée-sortie-mise-à-jour).

## Points d'arrêt, marqueurs et actions

- **Point d'arrêt** (panneau STOP rouge, **Code › Add Stop Point at Playhead**) : la lecture s'arrête à cette image et attend un `NEXT` ou un `STOP`. C'est utile pour une entrée en plusieurs étapes.
- **Marqueur** (**Animation › Add Marker**) : un repère nommé sur la timeline.
- **Action** (**Animation › Add Frame Action**) : un petit script JavaScript exécuté à une image précise. Voir [Le code JavaScript](Code-JavaScript).
- **Inverser une timeline** (bouton *Reverse* dans les réglages de la composition) : crée automatiquement une sortie à partir de l'entrée.
