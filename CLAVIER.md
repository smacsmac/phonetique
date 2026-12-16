# Le clavier de l'appli — partout où l'on écrit

Sur un téléphone ou une tablette, Phonétique a **son propre clavier**, aux
couleurs du thème : celui du quiz de grammaire, étendu à **tous les champs**.
Le clavier d'Android ne s'ouvre plus — ni dans le carnet d'un livre de La
Récolte, ni dans Mot en focus, ni dans le Grenier, ni dans les fenêtres
(l'indice d'une phrase de grammaire, le nom d'un paquet…).

```
Paramètres › Apparence › Clavier de l'appli      activé par défaut
```

Éteint, le clavier du téléphone revient **partout**, quiz de grammaire
compris : la réponse s'y tape alors dans un vrai champ, avec la rangée
d'accents (`à â ç é è ê ë î ï ô ù û œ ’`) au-dessous. Un **ordinateur** garde
toujours son vrai clavier, quel que soit le réglage.

Le réglage voyage avec les autres (voir [SYNCHRO.md](SYNCHRO.md)) ; il n'agit
que sur un écran tactile.

## Les touches

```
 ⌄   ‹   ›                         ⌨ Clavier du téléphone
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

La barre du haut :

| | |
|---|---|
| **⌄** | range le clavier |
| **‹ ›** | déplace le curseur d'une lettre (gardé enfoncé : en continu) |
| **⌨ Clavier du téléphone** | rouvre **ce champ-ci** avec le clavier d'Android, le temps d'y écrire — pour un emoji, la dictée, le coréen… En quittant le champ, le clavier de l'appli reprend sa place |

Le champ reste un vrai champ : **toucher le texte** y place le curseur, un
appui long sélectionne et propose **Coller**, comme d'habitude.

Le **retour d'Android** range d'abord le clavier ; une deuxième pression
recule d'un écran.

## Ce qui bouge quand il s'ouvre

Comme celui du téléphone, il pousse l'appli au-dessus de lui : l'écran
raccourcit, la ligne qu'on écrit reste en vue (dans le carnet, deux lignes de
marge au-dessus du clavier), les fenêtres remontent et les messages passent
au-dessus.

## Dans le quiz de grammaire

Le quiz garde **son** clavier, plus simple : pas de majuscules (le correcteur
n'en tient pas compte), pas de chiffres, et une grande touche **Vérifier**. Il
n'apparaît que le temps d'écrire une réponse. Voir [GRAMMAIRE.md](GRAMMAIRE.md).

Les deux claviers partagent le même geste : l'appui, l'effacement en continu,
les accents sous le doigt.

## Comment ça marche

Chaque champ (`<input>` de texte, `<textarea>`, éditeur `contenteditable`)
reçoit `inputmode="none"` dès qu'il paraît dans la page : le navigateur garde
le champ, mais n'appelle plus le clavier du système. Le clavier de l'appli tape
ensuite dedans à sa place (`execCommand('insertText')`), si bien que tout ce
que l'appli écoute d'habitude — la saisie, Entrée — se passe comme avant.
L'`inputmode` d'origine est gardé de côté (`data-cv-im`) et rendu quand on
éteint le réglage ou qu'on choisit **Clavier du téléphone**.

Dans le code : le bloc `LE CLAVIER DE L'APPLI` de `index.html` (`CV_APP`,
méthodes `_cv…`), et `_clavierBrancher`, le geste commun aux deux claviers.
