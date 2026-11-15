# Piloter avec CasparCG

Un template Graphixx est un **fichier `.html` autonome**. Copiez-le dans le dossier `templates` du serveur CasparCG, puis pilotez-le avec les commandes `CG` habituelles, depuis votre logiciel de régie, CasparCG Client ou un script.

## Les keys

La **Key** d'un élément (en haut de l'Inspector) est le nom du champ de données qui le remplit.

| Élément | La donnée reçue… |
|---|---|
| Texte | remplace le contenu |
| Image Loader | charge l'image (URL, ou code d'un jeu d'images) |
| Flag | choisit le drapeau par son code CIO |
| Progress Bar | règle la valeur (`65`, `65%`, `12/20`), avec animation |
| QR Code | change le contenu |
| Composition imbriquée | sert de préfixe : `_ligne1._nom` remplit l'élément `_nom` de la composition `_ligne1` |

Pour piloter **n'importe quel autre réglage** (couleur, largeur, position…), utilisez les **[liens de données](Liens-de-donnees)**.

## Les commandes

```
CG 1-20 ADD 1 "scoreboard" 1 "{\"_name1\":\"M. DURAND\",\"_flag1\":\"FRA\"}"   charger et jouer l'entrée
CG 1-20 UPDATE 1 "{\"_pts1\":\"40\"}"                                          mettre à jour
CG 1-20 NEXT 1                                                                   étape suivante
CG 1-20 INVOKE 1 "flash"                                                         déclencher une timeline ou une fonction
CG 1-20 STOP 1                                                                   jouer la sortie
```

Les données peuvent être envoyées en **JSON** ou au format **XML** de CasparCG (`<templateData><componentData id="f0">…`).

## Entrée, sortie, mise à jour

![Les réglages de composition](images/comp_settings.png)

Cliquez sur le nom de la composition en haut du panneau Layers pour afficher ses réglages. Dans la section **Playout**, chaque commande est associée à une timeline et à une image de départ :

| Commande | Par défaut |
|---|---|
| `play()` | joue la timeline `in` depuis l'image 0 |
| `stop()` | joue la timeline `out`, puis retire le graphique (case **remove**) |
| `next()` | joue la timeline `next`, ou reprend après un point d'arrêt |
| `update()` | joue la timeline `update` si elle existe, à chaque nouvelle donnée |

L'option **Hidden until play()** garde le template invisible tant que `PLAY` n'a pas été reçu, même si les données arrivent avant.

> **Le graphique disparaît d'un coup au STOP ?** Vérifiez que `stop()` pointe bien sur une timeline `out` qui a une durée et des keyframes. Vérifiez aussi qu'aucun script ne masque le graphique avant la fin de la sortie.

## Les données de test

La section **Test Data** des réglages de la composition (tableau *Key · Value* ou JSON) mémorise des données d'exemple. L'[aperçu](Apercu-et-verification) les envoie avec le bouton **UPDATE**. Elles sont enregistrées dans le projet, mais jamais dans le template.

## CG INVOKE

Deux façons de répondre à `CG INVOKE` :

- **Déclencheur de timeline** : dans la timeline, le champ *invoke* donne un nom à la timeline. `INVOKE 1 "flash"` la joue.
- **Fonction invoke** (**Code › Add Invoke Function**) : une fonction JavaScript avec paramètres, par exemple `INVOKE 1 "setScore(3, 2)"`.

Les deux se testent depuis l'aperçu, avec le champ *invoke* et le bouton **INVOKE**.

## Les logiciels de pilotage

Le template contient la **définition de ses champs** au format **GDD** (et la définition **SPX**). Les logiciels compatibles construisent automatiquement le formulaire de saisie. **File › Export Template Definition…** écrit aussi cette définition dans un fichier séparé. La case **Field** de l'Inspector expose un élément sans key dans cette définition.
