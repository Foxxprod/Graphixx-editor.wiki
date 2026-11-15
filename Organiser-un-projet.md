# Organiser un projet

Un projet Graphixx est **un seul fichier `.gfx`** : compositions, animations, images, polices, couleurs et code. Vous pouvez l'envoyer à un collègue tel quel, rien ne manquera.

## Les compositions

<img src="images/compositions.png" align="right" alt="Les compositions" width="280">

Le panneau **Compositions** liste tous les graphiques du projet.

- **Dossiers** : rangez les compositions par émission, par sport, par client. Glissez-déposez pour les déplacer, clic droit pour *Move to folder*.
- **État** (drapeau coloré) : *To do*, *In progress*, *To review*, *Done*, *Blocked*. Clic droit › *Status*.
- **Notes** (icône de note) : des consignes, une liste de choses à faire, les données attendues. Elles sont aussi transmises à l'[assistant Claude](Assistant-Claude).
- **Template ou sous-composition** :
  - un **template** (icône orange) est exporté pour CasparCG ;
  - une **sous-composition** est utilisée dans d'autres compositions mais n'est pas exportée seule.
- **Double-clic** : ouvre la composition. **Clic droit** : dupliquer, définir comme principale, exporter…

<br clear="right">

## Les assets

Le panneau **Assets** contient tout ce que le projet utilise :

| Onglet | Contenu |
|---|---|
| **Images** | Images importées, avec aperçu, poids et liste des éléments qui les utilisent |
| **Fonts** | Polices intégrées. Plusieurs graisses d'une même famille sont regroupées |
| **Media** | Séquences d'images, vidéos, animations Lottie, jeux d'images |
| **Colors** / **Gradients** | Les couleurs et dégradés du projet, à glisser sur un élément ou un champ |
| **Flags** | Les 206 drapeaux fournis avec le logiciel |

- **Importer** : bouton d'import, ou glisser des fichiers depuis l'Explorateur sur le panneau ou le canvas.
- **Glisser un asset** sur un champ de l'Inspector (image, police, couleur) le remplit directement.

## La charte : couleurs et dégradés

Enregistrez les couleurs de la charte graphique dans **Assets › Colors**, depuis le sélecteur de couleur ou le bouton +. Elles se réutilisent en un glisser-déposer ou en un double-clic sur les éléments sélectionnés. Les dégradés fonctionnent de la même façon.

## Sauvegardes et annulation

- **Annulation illimitée** (`Ctrl+Z` / `Ctrl+Y`), y compris pour les modifications faites par Claude.
- **Sauvegarde automatique** toutes les 2 minutes (réglable dans **Edit › Preferences…**), avec **récupération** proposée au démarrage après un plantage.
- **Copies de sécurité** : à chaque enregistrement, la version précédente est copiée dans le dossier `.gfx_backups`, à côté du projet (les 5 dernières sont gardées).
- **Quitter** demande confirmation s'il reste des modifications non enregistrées.
