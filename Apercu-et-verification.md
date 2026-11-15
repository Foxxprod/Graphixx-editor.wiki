# Aperçu et vérification

## L'aperçu (Preview)

**File › Preview** (`F5`) ouvre le panneau **Preview**. Il exporte le template et le joue dans un vrai moteur **Chromium**, comme CasparCG : ce que vous y voyez est ce qui passera à l'antenne.

![L'aperçu](images/preview.png)

- **UPDATE**, **PLAY**, **NEXT**, **STOP**, **REMOVE** : les commandes de CasparCG.
- **INVOKE** : saisissez un nom de timeline ou un appel de fonction (`setScore(3, 2)`).
- **Auto** : renvoie automatiquement les données à chaque modification.
- **XML** : envoie les données au format XML de CasparCG au lieu du JSON.
- **Tableau Key · Value / JSON** : les données de test de la composition.
- **La console** (à droite) : les appels envoyés et les messages du code JavaScript, erreurs comprises.
- **Le fond** (liste en haut) : transparent, noir, mire ou photo, pour juger le graphique en situation.

## L'aperçu de l'entrelacement

**View › Interlace Preview (1080i)…** simule la diffusion entrelacée (1080i50). Elle met en évidence le scintillement des lignes horizontales fines et le peigne des mouvements rapides. Vous choisissez :
- le mode : trame tissée, trame paire ou trame impaire ;
- l'ordre des trames ;
- la cadence.

## Project Check

**File › Check Project (self-contained, CasparCG)…** inspecte le projet avant la diffusion :

![Project Check](images/project_check.png)

- **Autonomie** : une police non intégrée, une image référencée par un chemin local (introuvable sur le serveur) ou chargée depuis internet.
- **Compatibilité CasparCG** : du code JavaScript trop récent pour la version de Chromium de votre serveur. Choisissez la version en haut à droite : 2.3, 2.4 ou 2.5.
- **Animation** : une animation qui commence avant que l'élément n'apparaisse (il « surgit »), ou qui continue après sa disparition.
- **Assets** : un drapeau dont le code est inconnu, un fichier manquant.

**Double-cliquez sur une ligne** pour aller à l'élément ou au code concerné. Le bouton **Embed missing fonts** corrige les polices en un clic.

Le Project Check s'exécute aussi automatiquement à l'export s'il trouve un problème bloquant.
