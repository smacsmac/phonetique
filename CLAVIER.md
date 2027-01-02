# Le clavier de l'appli — partout où l'on écrit

Sur un téléphone ou une tablette, Phonétique a **son propre clavier**, aux
couleurs du thème : celui du quiz de grammaire, étendu à **tous les champs**.
Le clavier d'Android ne s'ouvre plus — ni dans le carnet d'un livre de La
Récolte, ni dans Mot en focus, ni dans le Grenier, ni dans les fenêtres
(l'indice d'une phrase de grammaire, le nom d'un paquet…). L'appli ne
l'appelle **jamais**, et s'il se montre quand même, elle le renvoie (voir
[Le clavier d'Android, tenu à l'écart](#le-clavier-dandroid-tenu-à-lécart)).

```
Paramètres › Apparence › Clavier de l'appli      activé par défaut
```

Éteint, le clavier du téléphone revient **partout** — c'est le seul moyen
de le retrouver (pour un emoji, la dictée…) —, quiz de grammaire
compris : la réponse s'y tape alors dans un vrai champ, avec la rangée
d'accents (`à â ç é è ê ë î ï ô ù û œ ’`) au-dessous. Un **ordinateur** garde
toujours son vrai clavier, quel que soit le réglage.

Le réglage voyage avec les autres (voir [SYNCHRO.md](SYNCHRO.md)) ; il n'agit
que sur un écran tactile.

## Les touches

```
              ⌄   ‹   ›
 q  w  e  r  t  y  u  i  o  p
  a  s  d  f  g  h  j  k  l
 ⇧   z  x  c  v  b  n  m  '   ⌫
 ?123   -   ,     espace     .   ⏎
```

- **Les accents** — comme sur un téléphone : on **garde le doigt sur la
  lettre** et ses accents s'ouvrent au-dessus, le plus fréquent juste
  au-dessus du doigt. On glisse jusqu'au bon et on lève le doigt ; lever sans
  bouger prend le premier ; descendre loin sous la touche y renonce.
  `e` → `é è ê ë`, `a` → `à â æ`, `c` → `ç`, `i` → `î ï`, `o` → `ô œ`,
  `u` → `ù û ü`, `y` → `ÿ`. En majuscule, les accents aussi (`É`, `À`…).
- **La ponctuation**, sous le doigt de la même façon : `'` → `’ « » "`,
  `.` → `… ! ? : ;`, `,` → `; : ! ?`, `-` → `– — _`.
- **⇧** — une majuscule ; deux touches rapides la verrouillent (la touche se
  souligne), une troisième la libère. Dans un texte (le carnet, une
  définition), la majuscule se pose **toute seule en début de phrase** —
  au début, après `. ! ? …` suivis d'une espace, et à la ligne. Pas dans un
  champ d'une ligne, où l'on tape le plus souvent un mot.
- **?123** — chiffres et signes (`@ # € $ % & - + ( ) * " ' : ; ! ? /`) ;
  **=\\<** en ouvre une deuxième page (`~ | • ° ^ = { } [ ] « » < > _ …`) ;
  **ABC** revient aux lettres. Un champ de nombres (l'année de parution, la
  taille du texte) s'ouvre directement sur les chiffres.
- **⌫** efface ; gardé enfoncé, il efface en continu.
- **⏎** — dans un texte, va à la ligne. Dans un champ d'une ligne, il valide
  (cherche le mot dans Mot en focus, enregistre l'indice…) puis range le
  clavier, comme le ferait celui du téléphone.

**À deux pouces**, on tape aussi vite qu'on veut : une touche compte même si
la précédente n'est pas encore levée — lettre, Entrée ou Vérifier. Une seule
exception : pendant que des accents sont ouverts, on choisit, et l'autre pouce
ne tape pas.

La barre du haut :

| | |
|---|---|
| **⌄** | range le clavier |
| **‹ ›** | déplace le curseur d'une lettre (gardé enfoncé : en continu) |

Le champ reste un vrai champ : **toucher le texte** y place le curseur, un
appui long sélectionne et propose **Coller**, comme d'habitude.

Le **retour d'Android** range d'abord le clavier ; une deuxième pression
recule d'un écran.

## Le Grenier, au clavier d'un ordinateur

Pendant une séance du Grenier, sur un ordinateur (ou une tablette avec un
clavier), quatre touches à la suite notent la carte, et une cinquième la
retourne :

| touche | |
|---|---|
| **Q** | À revoir |
| **W** | Difficile |
| **E** | Bien |
| **R** | Facile |
| **V** | voir le verso — et, au verso, retourner au recto : la même touche fait l'aller et le retour |

C'est la **place** de la touche qui compte, pas sa lettre : sur un clavier
AZERTY, ce sont les mêmes quatre touches en haut à gauche (`A Z E R`). Une
touche **clique le bouton qu'on voit**, et ne fait rien quand il n'est pas là
(fin de séance, autre écran). Elle se tait quand on écrit (la définition, le
contexte), avec Ctrl, Alt ou ⌘ (Ctrl+R et Ctrl+W restent au navigateur), et
quand elle se répète : une touche gardée enfoncée ne note qu'une carte.
L'infobulle de chaque bouton rappelle sa touche.

Dans le hub, Phonétique est dans un cadre : un clic dans la page lui donne
le clavier.

Dans le code : `_grClavierBrancher` et `_GR_TOUCHES`, à côté de
`_grFlipCard`.

## Ce qui bouge quand il s'ouvre

Comme celui du téléphone, il pousse l'appli au-dessus de lui : l'écran
raccourcit, la ligne qu'on écrit reste en vue (dans le carnet, deux lignes de
marge au-dessus du clavier), les fenêtres remontent et les messages passent
au-dessus.

## Le clavier d'Android, tenu à l'écart

Android rouvre parfois son clavier **de lui-même**, sans que la page le
demande : surtout quand on **revient dans l'appli** par l'écran d'accueil
alors qu'un champ était ouvert. Deux gardes, quand le réglage est allumé :

- **En quittant l'appli** (écran d'accueil, autre appli, écran verrouillé),
  le champ ouvert est refermé : le carnet s'enregistre, le clavier se range.
  Au retour, rien n'est ouvert — Android n'a rien à rouvrir. On touche le
  texte (ou **Écrire à la suite**) pour reprendre.
- **S'il se montre malgré tout**, l'appli le voit (le haut de l'écran
  visible rapetisse) et le renvoie aussitôt : le champ lâche le focus le
  temps qu'il se range, puis le reprend, **curseur à sa place**, avec le
  clavier de l'appli. S'il revenait sans cesse (plus de trois fois en six
  secondes), le champ se refermerait plutôt que de se battre avec lui.

## Dans le quiz de grammaire

Le quiz garde **son** clavier, plus simple : pas de majuscules (le correcteur
n'en tient pas compte), pas de chiffres, et une grande touche **Vérifier**. Il
n'apparaît que le temps d'écrire une réponse. Voir [GRAMMAIRE.md](GRAMMAIRE.md).

Les deux claviers partagent le même geste : l'appui, l'effacement en continu,
les accents sous le doigt.

## Comment ça marche

Chaque champ (`<input>` de texte, `<textarea>`, éditeur `contenteditable`)
reçoit `inputmode="none"` et `virtualkeyboardpolicy="manual"` dès qu'il paraît
dans la page : le navigateur garde le champ, mais n'appelle plus le clavier du
système, ni au toucher ni au focus. Le clavier de l'appli tape
ensuite dedans à sa place (`execCommand('insertText')`), si bien que tout ce
que l'appli écoute d'habitude — la saisie, Entrée — se passe comme avant.
Les réglages d'origine sont gardés de côté (`data-cv-im`, `data-cv-vk`) et
rendus quand on éteint le réglage.

La garde (`_cvGarder`) : `visibilitychange` referme le champ quand l'appli
passe en arrière-plan ; `visualViewport` (et `navigator.virtualKeyboard`, là
où il existe) dit si le clavier du système mange le bas de l'écran — plus de
120 px. Il est alors renvoyé par `navigator.virtualKeyboard.hide()`, et
s'il reste là, par un aller-retour du focus (`_cvRebondir`) : sans geste du
doigt, le navigateur ne le rappelle pas.

Dans le code : le bloc `LE CLAVIER DE L'APPLI` de `index.html` (`CV_APP`,
méthodes `_cv…`), et `_clavierBrancher`, le geste commun aux deux claviers.
