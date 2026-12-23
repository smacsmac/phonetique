# Le Grenier — quelques gestes

Les touches du clavier (Q W E R pour noter, V pour retourner la carte) sont
dans [CLAVIER.md](CLAVIER.md).

## Annuler la dernière carte, depuis l'écran de fin

Pendant une séance, la flèche **↶** de l'en-tête défait la dernière note.
Une erreur sur **la dernière carte du paquet** ne se voyait pourtant que sur
l'écran de fin, et il était trop tard : la séance était déjà oubliée, et
l'annulation avec elle.

L'écran de fin a maintenant la même flèche, à la même place, et un bouton
**Annuler la dernière carte** sous « Retour aux paquets ». Ils ramènent à la
dernière carte, sa note défaite : la carte retrouve son état d'avant (son
intervalle, sa prochaine échéance), les compteurs aussi. On la renote, et la
séance reprend où elle en était — l'écran de fin revient quand c'est
vraiment fini. On peut annuler plusieurs cartes de suite.

La séance finie est **mise de côté** (`_grSessionFinie`), pas gardée comme
séance en cours : rouvrir ce paquet plus tard commence une séance neuve,
sans retomber sur l'ancien écran de fin.

« Retour aux paquets » ne s'étire plus sur toute la hauteur de l'écran :
il avait pris `flex: 1` de son style commun.
