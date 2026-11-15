# FAQ et dépannage

### Le graphique disparaît d'un coup au STOP, sans animation de sortie

Vérifiez trois points :
- dans les réglages de la composition (section **Playout**), `stop()` doit pointer sur une timeline `out` qui a une durée et des keyframes ;
- si un script intercepte le stop (`graphixx.useOnStop`), il doit appeler `next()`, sinon la sortie ne se joue pas ;
- aucun script ne doit masquer le graphique pendant la sortie.

Testez dans l'[aperçu](Apercu-et-verification) avec le bouton **STOP**.

### Un élément apparaît d'un coup au lieu de s'animer

Son animation commence probablement **avant** que l'élément ne soit visible (sa plage *In / Out*, section **Layer**). Les keyframes concernées sont **rouges** dans la timeline, et le [Project Check](Apercu-et-verification#project-check) le signale. Déplacez les keyframes, ou le début de la plage.

### Les polices ne sont pas les bonnes dans CasparCG

La police n'est probablement pas intégrée au template et n'est pas installée sur le serveur. Utilisez **File › Embed Missing Fonts**, ou le bouton du Project Check, puis exportez à nouveau.

### Le drapeau n'apparaît pas

Le code envoyé n'est pas un code CIO connu. Pour l'Allemagne, c'est `GER` et non `DEU` ; pour la Suisse, `SUI` ; pour les Pays-Bas, `NED`. Dans l'éditeur, un cadre gris « XYZ ? » signale le code inconnu.

La liste complète est dans l'onglet **Assets › Flags** : survolez un drapeau pour voir son pays.

### Le template fonctionne dans l'aperçu mais pas dans CasparCG

- Lancez le **Project Check** en choisissant la version de votre serveur (CasparCG 2.3 utilise un Chromium ancien, la version 63).
- Vérifiez qu'aucune image n'est référencée par un **chemin local** de votre ordinateur.
- Vérifiez que le fichier copié est bien le dernier export.

### Les données n'arrivent pas dans le bon élément

La key envoyée doit être **exactement** celle de l'élément : attention aux majuscules et au `_`. Pour un élément dans une composition imbriquée, utilisez `cléComposition.cléElément`.

### Comment animer l'entrée jusqu'à une valeur reçue (barre, score) ?

Pour une barre de progression, animez son réglage **Reveal** de 0 à 100 % dans la timeline `in` : la barre pousse jusqu'à la valeur reçue. Pour un autre réglage, utilisez un [lien de données](Liens-de-donnees) avec une transition.

### Graphixx s'est fermé brutalement

Au redémarrage, Graphixx propose de **récupérer** la dernière sauvegarde automatique. Les versions précédentes sont aussi conservées dans le dossier `.gfx_backups`, à côté de votre fichier `.gfx`.

### Où signaler un problème ?

Ouvrez une *issue* sur le dépôt GitHub. Joignez le message d'erreur, la version de Graphixx (**Help › About**) et, si possible, le projet `.gfx` concerné.
