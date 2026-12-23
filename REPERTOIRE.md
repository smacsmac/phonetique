# Le Répertoire — choisir des mots

Un **appui long** sur un mot (ou un clic droit sur un ordinateur) le
choisit. Ensuite, un simple toucher en choisit d'autres, dans n'importe quel
dossier.

## La barre, au-dessus du dossier

Dès qu'un mot est choisi, une barre paraît : le mot (ou « 2 mots
sélectionnés »), **✕** pour tout relâcher, et dessous :

| bouton | ce qu'il fait |
|---|---|
| **Comparer →** | ouvre les deux mots côte à côte dans Mot en Focus (à exactement deux) |
| **Déplacer** | change les mots choisis de dossier — et leurs cartes de paquet |
| **Supprimer** | retire les mots choisis |

Elle se pose **juste au-dessus du dossier du dernier mot choisi** : choisir
un mot du 4ᵉ dossier la fait paraître entre le 3ᵉ et le 4ᵉ. Avant, elle
s'ouvrait en tête de tous les dossiers, loin de ce qu'on regardait.

### Le mot reste sous le doigt

En paraissant en haut, la barre poussait toute la liste vers le bas : le
mot qu'on venait de presser glissait sous le pouce. Maintenant, tout ce qui
change de hauteur au-dessus du mot — la barre qui paraît, qui change de
dossier, qui s'en va — est rendu à la page en la faisant défiler d'autant,
d'un coup (`_repSousLeDoigt`).

Trois détails le rendent exact :

- l'ancrage automatique du navigateur est coupé (`overflow-anchor: none`),
  sinon il compenserait une deuxième fois ;
- une ligne choisie garde sa hauteur (`min-height`) : elle échange son
  haut-parleur contre « déplacer » et la corbeille, un peu moins hauts, et
  perdait 2 px ;
- de la marge sous le dernier dossier : tout en bas de la page, celle-ci ne
  pourrait pas défiler d'autant que la barre est haute.

## Déplacer, c'est déplacer la carte aussi

Un dossier du Répertoire et un paquet du Grenier vont par paires : ils
portent le même nom. **Déplacer** (dans la barre, ou le bouton dossier d'une
ligne choisie) range les mots dans le dossier choisi **et** leurs cartes dans
le paquet du même nom.

Avant, le bouton d'une ligne ne déplaçait que le mot. La réconciliation
(`_syncReconcile`) voyait alors sa carte restée dans l'ancien paquet, et
remettait le mot dans l'ancien dossier — ou l'y dupliquait.

Si un mot était déjà dans le dossier d'arrivée, les deux n'en font plus
qu'un, et des deux cartes on garde la plus travaillée (la règle de
`_grDeduplicateCards`).
