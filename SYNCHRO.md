# Synchro de Phonétique sur le réseau local

Tes cartes, mots et scores partagés entre le PC, le Chromebook et le téléphone,
**sans nuage** : tout reste chez toi. Chaque appareil garde ses données et
fonctionne sans réseau ; la synchro est une étape séparée qui ne bloque jamais.

```
PC Windows ── phonetique-sync.mjs (Node, zéro dépendance)
                ├─ http  :8790  → appli + /ca.crt + données
                └─ https :8791  → appli installable (PWA), certificat auto-généré

Source de vérité : un seul phonetique-donnees.json sur le PC
```

## Mise en route sur le PC

1. Node 18 ou plus récent.
2. Mets dans un même dossier : `index.html`, `phonetique-sync.mjs`,
   `phonetique-cert.mjs`, `phonetique-sync.cmd`.
3. Double-clique **`phonetique-sync.cmd`** (ou `node phonetique-sync.mjs`).
4. Au premier lancement, Windows demande l'autorisation réseau :
   accepte pour les réseaux **privés**.

La fenêtre affiche les adresses à utiliser. Laisse-la ouverte ; `Ctrl+C` arrête.

> Le port par défaut est **8790** (https sur 8791), différent de `noter` pour
> que les deux serveurs tournent en même temps sans se marcher dessus.

## Réglages du serveur

Tous facultatifs, à poser dans `phonetique-sync.cmd` :

| réglage | rôle |
|---|---|
| `PORT` | http ; https = `PORT+1` (défaut 8790) |
| `PHON_HOST` | l'adresse ou le nom mis en avant, et ajouté au certificat |
| `PHON_DISPLAY` | `standalone` (défaut) ou `fullscreen` une fois installée |
| `PHON_IMAGES` | où ranger les images sauvegardées |
| `PHON_KINDLE` | où chercher `My Clippings.txt` et `vocab.db` (défaut : le dossier de l'appli) |
| `PHON_COUVERTURES` | où chercher les vignettes de couverture (défaut : `kindle-couvertures/`) |
| `PHON_APP` / `PHON_DATA` | chemins du `.html` servi et du json partagé |

## Sur chaque appareil

Ouvre l'appli, va dans **Paramètres › Synchro** : l'adresse du PC, la case
**synchro automatique** — sur tous les appareils : le PC, le portable, le
Chromebook, le hub. C'est tout ce que le panneau montre ; le reste est replié
sous **plus d'options**.

<img src="apercu-synchro.png" alt="le panneau Synchro" width="380">

### La synchro

Tous les appareils fusionnent, dans les deux sens : ce que tu fais sur l'un
part au PC, et ce qui a été fait ailleurs revient. Un quiz fini sur le PC se
retrouve sur le portable, et l'inverse.

Avec **synchro automatique**, ça part au même rythme que `noter` :

| quand | pourquoi |
|---|---|
| en quittant l'appli — autre onglet, autre application, autre vue du hub, couvercle fermé | le dernier envoi avant que le navigateur l'endorme. C'est là que se perdait le quiz du PC |
| à la fin d'un quiz de grammaire ou d'une séance du Grenier | ce que tu viens de faire est sur le serveur avant même que tu changes d'écran |
| au retour sur l'appli, au retour du réseau | pour trouver tout de suite ce qui a été fait ailleurs |
| toutes les 45 secondes | même cachée, tant que le navigateur la laisse tourner |

Une adresse qu'on vient de taper est essayée tout de suite, par une vraie
synchro, et un message dit ce qu'elle a rapporté (c'était le bouton
« tester »). **synchroniser maintenant** fait la même chose à la demande. La
ligne d'état aussi :

- `à jour · 20 h 40 · 1 quiz reçu` — le quiz du PC vient d'arriver ;
- `hors réseau · 3 modifications en attente` quand le PC est éteint — ce
  n'est pas une erreur, juste une attente.

Un appareil qui n'a rien de neuf **n'écrit pas** sur le serveur. Sans cela,
la synchro des 45 secondes réécrirait le fichier en continu, et comme le
serveur archive une copie horodatée à chaque écriture en n'en gardant que 30,
l'historique entier tournerait en vingt minutes.

### plus d'options

Ce qui sert une fois par an, replié (et qui reste ouvert si on l'a ouvert) :

- **Revenir à une version** — *depuis le serveur…* (une des 30 copies de
  `phonetique-copies/`) ou *depuis un fichier…*. Les deux *remplacent* tout,
  et téléchargent d'abord une copie de l'état actuel ;
- **Images** — *envoyer* (la synchro le fait déjà seule), *exporter…* et
  *importer…* pour les emmener d'une adresse à une autre (voir « Les
  images ») ;
- **Sans serveur** — *fusionner un fichier…* (voir plus bas) ;
- les adresses de secours connues, et l'astuce `chrome://webapks` quand le
  navigateur ne propose pas l'installation.

Il n'y a plus de choix « réseau local / fichier partagé » : fusionner un
fichier marche sans changer de mode. Un appareil resté en « fichier
partagé » revient de lui-même au réseau local, sa case « automatique »
gardée telle quelle.

### Il n'y a plus de mode « sauvegarde »

Il envoyait l'état de l'appareil **sans jamais rien reprendre**, et écrasait
ce que le serveur contenait. La pastille restait verte — le serveur répondait
bien — mais ce qui était fait ailleurs n'arrivait jamais : un quiz fini sur
le PC n'apparaissait pas sur le portable, et le portable l'effaçait même du
serveur à son envoi suivant.

Un appareil qui y était passe de lui-même au **réseau local** à l'ouverture
de la nouvelle version, et le dit une fois. Rien ne se perd au passage : sa
première synchro fusionne, elle n'écrase pas. Ce que l'autre appareil avait
fait et gardé chez lui arrive donc à ce moment-là.

### L'écran ne se redessine plus sous tes yeux

Une synchro qui rapporte du neuf ne refait plus l'écran sur-le-champ. Il est
seulement marqué « en retard », et se met à jour à un moment où ça ne se voit
pas :

- au **prochain changement d'écran** ;
- quand l'appli est **cachée** — un autre onglet, une autre application, une
  autre vue du hub ;
- dans les **secondes qui suivent son retour**, avant que tu aies touché à
  quoi que ce soit. Passé ce délai, on attend le changement d'écran.

Jamais en plein quiz, en pleine séance du Grenier, pendant que tu écris ou
qu'une fenêtre est ouverte. Et sans l'animation de passage d'un écran à
l'autre : l'écran est remplacé tel quel, à la même hauteur de défilement.

> Le clignotement venait surtout d'ailleurs. La Récolte se croyait modifiée à
> chaque fusion — sa date était remise à l'heure même quand rien n'avait
> bougé — et l'écran entier se refaisait, animation comprise, **toutes les
> 45 secondes**, même seul sur un appareil. Elle ne s'enregistre plus que si
> quelque chose a vraiment changé.

### Sans serveur

**plus d'options › fusionner un fichier…** fusionne un `.json` venu
d'ailleurs, au lieu d'écraser comme le fait l'import classique.

### Chromebook et PC

Une copie locale du `.html` fonctionne et s'ouvre même hors réseau. Vise
`http://<IP-du-PC>:8790`.

### Une adresse par application

Sur Android, le raccourci que crée le navigateur à l'installation revendique
**l'hôte entier, sans regarder le port**. Deux applications servies depuis la
même adresse se marchent donc dessus : la seconde ne peut plus s'installer, le
navigateur proposant d'ouvrir la première à la place.

D'où la répartition :

| application | adresse |
|---|---|
| `noter` | `192.168.50.184` — l'adresse en chiffres |
| Phonétique | `smac` — le nom de la machine |

Le nom vient de l'annuaire de la box, qui inscrit les appareils qu'elle
connaît. `PHON_HOST=smac` dans le lanceur suffit : le serveur met ce nom en
tête et **l'ajoute au certificat**, sans toucher à l'autorité déjà installée
sur le téléphone.

N'ouvre pas Phonétique par l'adresse en chiffres, ni `noter` par le nom, sinon
le conflit se reforme dans l'autre sens.

> ⚠️ Ne cherche pas à donner une deuxième adresse IP au PC avec
> `New-NetIPAddress` : sur une carte en DHCP, cette commande bascule la carte
> en statique et **efface l'adresse, la passerelle et les DNS**. Le PC perd sa
> connexion. Pour réparer : `Set-NetIPInterface -InterfaceAlias "Ethernet"
> -Dhcp Enabled` puis `ipconfig /renew`. Le nom d'hôte fait le même travail
> sans aucun risque.

### Téléphone Android

1. Installe l'autorité : ouvre `http://<IP>:8790/ca.crt`, puis
   Paramètres › Sécurité › Chiffrement et identifiants › Installer un
   certificat › **Certificat CA**. Android exige un code de verrouillage.
2. Ouvre `https://<IP>:8791`.
3. Menu du navigateur › **Installer l'application**.

**Prends l'adresse en chiffres**, pas le nom en `.local` : Android ne sait
généralement pas le résoudre, même si le certificat le couvre et qu'il marche
depuis le PC.

⚠️ Installer une autorité sur un téléphone signifie que la clé privée restée
sur le PC peut usurper n'importe quel site auprès de cet appareil. Le dossier
`phonetique-certs/` ne doit jamais quitter ta machine — il est exclu du dépôt
par `.gitignore`.

## Sans serveur : fusionner un fichier

**Paramètres › Synchro › plus d'options › fusionner un fichier…** prend un
`.json` exporté depuis un autre appareil (Paramètres › Données › Exporter ;
clé USB, dossier partagé, nuage) et le **fusionne** au lieu d'écraser —
contrairement à l'import classique. Puis **Données › Exporter** pour
rapporter le résultat.

## Les fichiers de la liseuse

Dépose `My Clippings.txt` et `vocab.db` à côté de `index.html` : le serveur les
recense sur `/kindle`, et **Le Labo › La Récolte › Depuis le serveur** met tes
mots surlignés à jour sans rien téléverser depuis le téléphone.

Le serveur ne publie que les fichiers qu'il a lui-même recensés, jamais un
chemin venu du réseau. Voir [RECOLTE.md](RECOLTE.md).

## Les images

Les images générées par l'appli **ne sont pas dans un dossier** : elles vivent
dans une base interne du navigateur (IndexedDB, `pho_images`). Deux
conséquences qui surprennent :

- **Elles sont liées à l'adresse d'ouverture.** Passer de
  `https://192.168.50.184:8791` à `https://smac:8791` change d'origine : les
  images restent sur l'appareil, mais deviennent invisibles pour la nouvelle
  adresse. Les cartes s'affichent alors avec « ⚠ image introuvable ».
- **Rien ne les sauvegarde**, ni l'export, ni la synchro des cartes.

Le serveur leur donne donc de vrais fichiers, dans `phonetique-images/`
(modifiable par `PHON_IMAGES`), nommés d'après leur clé : `img_….png`.

**Envoyer** — rien à faire non plus : la synchro automatique envoie celles
qui manquent au serveur, au plus toutes les dix minutes, et tout de suite
quand une image vient de naître sur l'appareil. Paramètres › Synchro › plus
d'options › Images › **envoyer** le fait à la demande ; le panneau indique
combien il en reste à envoyer et où elles atterrissent sur le PC.

**Récupérer** — rien à faire : quand une carte réclame une image absente de la
base locale, l'appli va la chercher sur le serveur et la remet en base. Une
carte reçue d'un autre appareil retrouve donc son image toute seule.

### Récupérer des images d'une ancienne adresse

Si des images ont disparu après un changement d'adresse, elles sont encore là,
sous l'ancienne origine — y compris un ancien lien GitHub Pages. Il faut donc
ouvrir l'appli **à cette ancienne adresse** pour les atteindre.

Elles ne sont pas trouvables comme fichiers sur l'appareil : le navigateur les
garde dans son stockage privé, inaccessible sans rooter le téléphone.

**Par un fichier** (marche partout, même sans serveur joignable) :

1. Ouvre l'appli à l'**ancienne** adresse.
2. Paramètres › Synchro › plus d'options › Images › **exporter…**
3. Ouvre l'appli à la **nouvelle** adresse.
4. Paramètres › Synchro › plus d'options › Images › **importer…**

**Par le serveur** (si l'ancienne adresse peut le joindre) : à l'étape 2,
utilise plutôt plus d'options › Images › **envoyer**. Rien à faire à
l'arrivée : les images reviennent d'elles-mêmes au fil de l'affichage.

> Une page servie depuis une adresse publique (GitHub Pages) vers un serveur
> du réseau local se heurte parfois au blocage « réseau privé » d'Android.
> D'où la voie par fichier, qui ne dépend d'aucun réseau.

## Hors du réseau

L'appli s'ouvre et fonctionne sans le PC : les données vivent sur l'appareil,
la synchro n'est qu'une étape séparée.

Encore faut-il qu'elle n'attende pas le serveur pour s'afficher. Un PC absent
du réseau ne **refuse** pas la connexion — il ne répond pas. Les paquets
partent, rien ne revient, et le système attend sa minute entière avant
d'abandonner. Le service worker s'arrête donc au bout de **trois secondes** et
sert sa copie.

Ces trois secondes couvrent l'**établissement** de la réponse, pas le
transfert : `fetch` rend la main dès que les en-têtes arrivent, et le corps
continue ensuite à son rythme. Un téléchargement lent n'est pas pénalisé ;
seule une connexion qui ne s'établit jamais l'est. Remplacer `index.html` et
rouvrir montre donc toujours le neuf du premier coup.

La requête partie continue en arrière-plan et rafraîchit la copie : même
quand le délai a joué, l'ouverture suivante aura la dernière version.

Ce que cette phrase suppose mérite d'être dit, parce que c'est là que ça
cassait. Le navigateur peut arrêter un service worker dès que sa réponse est
rendue — et sur un téléphone il ne s'en prive pas. L'écriture dans la réserve,
lancée après coup, était alors interrompue avant d'aboutir : la copie gardée
restait celle de l'installation, **indéfiniment**. On remplaçait `index.html`
sans que rien ne change hors réseau. L'écriture est désormais déclarée au
navigateur (`waitUntil`), qui garde le service worker en vie jusqu'à ce
qu'elle soit finie.

## Quelle version ai-je sous les yeux ?

Le serveur inscrit dans la page la **date du fichier** qu'il vient de servir,
et `Paramètres › Synchro` l'affiche :

```
Version : 2026-09-30 14:12:05
```

Si le PC en a une plus récente, la ligne passe en jaune et le dit ; l'appli le
signale aussi une fois par session. « Copie locale » signifie que la page a
été ouverte sans serveur — un fichier `.html` gardé sur l'appareil, qui ne
peut pas savoir ce qu'il y a sur le PC.

C'est le moyen de trancher en un coup d'œil entre « l'appli n'a pas la
fonctionnalité » et « l'appli n'a pas la dernière version ».

> ⚠️ Le service worker ne se met à jour qu'au chargement suivant. Après avoir
> remplacé `phonetique-sync.mjs`, **relance le serveur et ouvre l'appli une
> fois en étant chez toi** : sans ça, l'ancien service worker reste aux
> commandes et l'attente sans limite avec lui.

## Le bouton Retour d'Android

Il fait exactement ce que fait le bouton Retour de l'appli : revenir à l'écran
précédent. Une fenêtre ouverte (nouveau paquet, choix de dossier) se ferme
d'abord — sinon elle flotterait par-dessus l'écran suivant, vivant hors de la
zone que l'appli redessine.

Une fois à l'accueil, l'appli lâche prise et Android la ferme comme avant.

## Comment la fusion décide

Enregistrement par enregistrement, jamais fichier par fichier. Chaque carte
porte **trois horodatages indépendants** :

| horodatage | ce qu'il couvre |
|---|---|
| `uContent` | mot, API, définition, genre, étiquettes, couleur, suppression |
| `uReview`  | intervalle, facilité, répétitions, prochaine échéance |
| `uPlace`   | paquet d'appartenance |

Réviser une carte sur le téléphone pendant que tu corriges sa définition sur le
PC ne fait donc rien perdre : chaque groupe se compare séparément, et le plus
récent gagne — indépendamment des autres.

Le reste : scores et bilans fusionnent en **gardant le meilleur** ; les
réglages forment un bloc unique où le dernier appareil qui les modifie gagne ;
l'historique de recherche est une union dédoublonnée plafonnée à 30.

Les suppressions laissent une **pierre tombale** horodatée, purgée après
90 jours. Sans elle, l'autre appareil renverrait l'enregistrement à la synchro
suivante et il ressusciterait.

## Ce que le serveur ne fait pas

Il ne fusionne rien : il garde le dernier état complet envoyé par un appareil,
qui a déjà fusionné le distant avec son local. Il vérifie seulement que ce
qu'il reçoit ressemble à des données de Phonétique — un JSON valide mais
étranger écraserait tout.

Avant chaque écriture il fait une **copie horodatée** dans
`phonetique-copies/` (les 30 dernières) — d'où l'importance de ne lui
écrire que du neuf —, et l'écriture est **atomique** :
fichier temporaire puis renommage, pour qu'une coupure de courant ne laisse
jamais un fichier à moitié écrit.

## Si ça ne marche pas

| symptôme | cause probable |
|---|---|
| Un quiz fait sur le PC n'apparaît pas sur le portable, pastille verte comprise | un des deux appareils a encore l'ancienne version, et son mode « sauvegarde » : relance le serveur avec le nouvel `index.html`, puis rouvre l'appli sur chaque appareil — la ligne « Version » de Paramètres › Synchro le confirme |
| L'écran clignote toutes les 45 secondes | même cause : l'ancienne version |
| Marche sur le Chromebook, échoue sur le téléphone | l'en-tête `Access-Control-Allow-Private-Network` — le serveur l'envoie déjà ; vérifie que tu passes bien par lui |
| `DNS_PROBE_FINISHED_NXDOMAIN` sur Android | tu as utilisé un nom `.local` ; prends l'IP |
| L'appli installée ne s'ouvre plus | l'IP du PC a changé — réserve-la dans ta box |
| Bandeau rouge « ne peut rien enregistrer » | fichier ouvert depuis les Téléchargements Android (`content://`) : passe par l'adresse du serveur |
| L'appli servie ne s'ouvre pas hors réseau | c'est attendu en `http://` : utilise le lien de téléchargement du panneau, ou installe la version https |
| Le navigateur propose « ouvrir *l'autre appli* » au lieu d'installer | les deux applis partagent le même hôte — voir « Une adresse par application » |
| Avertissement de certificat sur `https://smac:8791` | le nom n'est pas encore dans le certificat : mets `PHON_HOST=smac` et relance |
| « ⚠ image introuvable » sur des cartes | l'image appartient à une autre adresse — voir « Récupérer des images d'une ancienne adresse » |
| Le port 8790 est pris | `PORT=8792 node phonetique-sync.mjs` |
| La Récolte ne trouve aucun fichier | `My Clippings.txt` et `vocab.db` ne sont pas dans le dossier servi — voir `PHON_KINDLE` |
| `'ode' n'est pas reconnu` au lancement | le `.cmd` a perdu ses fins de ligne Windows ; reprends le fichier fourni sans le réenregistrer depuis un éditeur Unix |
| L'appli met une minute à s'ouvrir hors de chez toi | l'ancien service worker est encore actif : relance le serveur et ouvre l'appli une fois chez toi |
| Le bouton Retour d'Android ferme l'appli | même cause — l'ancienne version est encore en place |

## Sauvegardes

Le fichier de données et ses copies vivent à côté du script et sont exclus du
dépôt. Ils sont ta vraie sauvegarde : pense à les copier ailleurs de temps en
temps.
