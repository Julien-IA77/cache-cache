# Cache-cache d'objets

Jeu entre amis pour Windows, version d'essai. Un joueur cache un petit objet, les autres le cherchent sans se faire repérer.

## [Télécharger le jeu (870 Mo)](https://github.com/Julien-IA77/cache-cache/releases/latest/download/CacheCache-windows.zip)

1. Extrais le zip, puis double-clique sur `CacheCache.exe`. Rien à installer.
2. Si Windows affiche un avertissement : « Informations complémentaires », puis « Exécuter quand même ». Le jeu n'est pas signé.
3. Tape l'adresse qu'on t'a donnée, et le mot de passe s'il y en a un, puis « Rejoindre ».

Tout le monde doit avoir la même version. Ce lien donne toujours la dernière. Depuis la 0.6, le jeu propose aussi les mises à jour au menu, sans tout retélécharger.

## Notice complète

```text
CACHE-CACHE D'OBJETS (nom provisoire), version d'essai

Un joueur cache un petit objet. Les autres savent lequel chercher.
Il est annoncé au début de la manche. Pour le revoir, il faut aller au
présentoir du salon. Quand tu l'as trouvé, clique dessus : toi seul le sais. Va ensuite
t'asseoir au salon avant la fin, l'air de rien. On peut aussi
s'asseoir sans avoir trouvé, pour tromper les autres.

Sept maps, qui alternent d'une manche à l'autre :
- Le Dernier Verre, un bar avec mezzanine, cuisine, réserve et ruelle ;
- L'Atelier de Marcel, un garage avec une fosse, une menuiserie et une cour ;
- Le Manoir des Quatre Horloges, avec sa bibliothèque à coursive, son salon chinois et un passage dérobé ;
- L'École Buissonnière, avec sa classe, son labo de chimie, sa salle de projection et sa cour ;
- Quai 13, un hangar du port la nuit, avec son conteneur, sa chambre froide, son ponton et une barque échouée ;
- Le Petit Théâtre, une petite map d'une seule salle : tout le monde se voit,
  on gagne en devinant qui a trouvé. Le rideau se lève quand on peut chercher ;
- Le Salon de Coiffure, l'autre petite map : années 60, tout en rose et en menthe,
  avec un store qui se lève. Les glaces sont peintes, elles ne reflètent personne.
Le réglage « Map » a aussi le choix « Petites maps », qui reste sur celles-là.
Pour n'en garder qu'une : réglage « Map » du menu Échap.
On peut aussi jouer dans des maps faites par des joueurs, voir plus bas.
Les portes et les tiroirs s'ouvrent : on peut cacher l'objet dans un tiroir
et le refermer. Certains petits objets se ramassent, se poussent et se
lancent.

Mets le son : on entend les pas, les portes et les fauteuils des autres.
Un mur ou une porte fermée étouffe les bruits et les voix. Accroupi, on
fait très peu de bruit. Les volumes sont dans « Options ».
Ce que tu trouves ne sonne que chez toi.

Si le jeu rame : Échap, « Options », « Qualité de l'image ». Tout le monde
voit les mêmes objets, quelle que soit la qualité.

Au menu, choisis ton animal et la couleur de son vêtement. On peut aussi en
changer au salon : Échap, « Joueurs ». Une couleur par joueur.


LANCER
  Garde CacheCache.exe où tu veux et double-clique dessus. Rien à installer.
  Windows peut afficher « Windows a protégé votre ordinateur », car le
  fichier n'est pas signé : « Informations complémentaires », puis
  « Exécuter quand même ».


METTRE À JOUR
  Au menu, le jeu regarde s'il existe une version plus récente. Si oui, un
  ticket apparaît en haut à droite : « Mettre à jour ». Il ne télécharge que
  ce qui change, puis redémarre tout seul. Tes réglages sont gardés.
  Il lui faut environ 3 Go libres le temps de l'installation.
  Rien n'est envoyé : le jeu lit seulement la page de téléchargement.


ESSAYER SEUL, AVEC DES JOUEURS SIMULÉS
  1. « Héberger une partie ».
  2. Échap, puis le bouton + sous « Joueurs simulés ». Chacun met
     quelques secondes à arriver. Cinq au maximum, le PC travaille plus à chacun.
  3. Échap pour fermer le menu, puis Entrée pour lancer.
  Pour ne jamais cacher toi-même : réglage « Qui cache » sur « Le bot ».
  « Difficulté du bot » va de Facile à Vicieux.


HÉBERGER POUR DES AMIS
  1. « Héberger une partie ». Si Windows demande une autorisation réseau,
     accepte pour les réseaux privés.
  2. L'adresse à donner s'affiche en haut à gauche. Échap, « Joueurs »,
     « Copier » pour la coller dans un message.
  3. Entrée quand tout le monde est là. À partir de 3 joueurs, c'est mieux.
  Tous les réglages sont dans le menu Échap, même pendant la partie. Ils
  sont gardés pour la fois suivante.
  Page haut et Page bas : 30 secondes de plus ou de moins.


REJOINDRE
  Tape l'adresse donnée par l'hôte, puis « Rejoindre ».
  Tout le monde doit avoir la même version du jeu.
  Même maison : l'adresse affichée suffit (elle commence souvent par 192.168).
  Réseau privé entre amis (Tailscale par exemple) : l'adresse en 100. suffit.
  Par internet : l'hôte ouvre le port UDP 24545 de sa box vers son PC et
  donne son adresse publique.
  Serveur dédié : tape son adresse et le mot de passe qu'on t'a donnés. Rien
  d'autre à installer. Le premier entré mène la partie : réglages, joueurs
  simulés et lancement sont dans son menu Échap. S'il part, le suivant mène.


MAPS DE LA COMMUNAUTÉ
  Une map est un seul fichier .json. Au menu : « Maps », « Ajouter une map ».
  Le jeu la vérifie quelques secondes, et dit pourquoi s'il la refuse.
  Puis héberge, Échap, « Maps », « Jouer ici ». Tes invités n'ont rien à
  installer : ils la reçoivent de toi.
  Pour en dessiner une : au menu, « Maps », « Créer une map ».
  Mode d'emploi : dossier « creer-une-map », fichier CREER_UNE_MAP.txt.


TOUCHES (elles se changent dans « Options », « Touches »)
  ZQSD            marcher (WASD sur un clavier anglais)
  Maj             courir
  Ctrl            s'accroupir
  Espace          sauter
  G               tenir : roue des gestes. Vise avec la souris, relâche. Pointer,
                  applaudir, danser, rire, pied de nez, doigt d'honneur...
  1, 2, 3, 4      raccourcis : pointer, hausser les épaules, applaudir, fouiller
  T               thermomètre : il dit si tu es près ou loin de l'objet
  V               tenir pour parler
  B               tenir pour chuchoter, à 3 mètres
  A               tenir : roue des mots rapides (Q sur un clavier anglais)
  I               tenir pour relire les indices (mode Les Indices) ou la
                  liste des objets (mode Chacun le sien)
  Clic gauche     poser l'objet, ou confirmer l'objet visé
  Clic droit      reprendre l'objet posé, ou lancer ce que l'on tient
  F               c'est caché, laisser entrer les chercheurs
  E               ouvrir ou fermer, ramasser ou poser, s'asseoir, se lever
  Échap           menu et réglages
                  « Me dégager » si tu restes coincé dans le décor
  F11             plein écran

COMPTER LES POINTS
  Chercheurs : 100 points si tu trouves tout de suite, puis de moins en
  moins à chaque seconde, jusqu'à 10. À la moitié du temps, il en reste 33.
  Seule compte l'heure où tu cliques sur l'objet, pas celle où tu t'assois :
  tu peux donc traîner et tromper les autres. Mais il faut être assis avant
  la fin, sinon c'est 10 points.
  Celui qui cache, sur 100 :
  - jusqu'à 50 pour l'audace : les joueurs ont eu l'objet sous les yeux, en
    face d'eux et d'assez près, sans le remarquer ;
  - jusqu'à 40 si on met longtemps à trouver ;
  - jusqu'à 10 si peu de joueurs trouvent.
  Si personne ne trouve, zéro. Le calcul est écrit sous le tableau des
  scores. Battle Royale ne compte pas de points : le dernier assis sort.

MODE LE GUIDE
  Réglage « Mode de jeu » sur « Le Guide », à partir de 2 joueurs. Mieux à 4 ou plus.
  Par équipes de deux. Un guide voit où est l'objet, à travers les murs. Son
  équipier le cherche et clique. Ils marquent les mêmes points. Les équipes
  et les rôles changent à chaque manche, et le bot cache toujours.
  Nombre impair : une équipe de trois, un guide et deux chercheurs, qui
  marque la moyenne des deux.
  Le guide ne clique pas, ne montre pas du doigt, ne fouille pas. Il parle,
  et les autres équipes entendent : chuchote avec B, ou mens-leur.
  Si le guide part, son équipier cherche seul. Si le chercheur part, son
  guide aide une autre équipe.
  Sans micro : tiens A, vise un mot, relâche. Chaud, froid, plus haut, plus
  bas, à côté. B tenu en même temps : le mot est chuchoté.
  Un joueur simulé comprend ces mots, pas ta voix.

MODE LES INDICES
  Réglage « Mode de jeu » sur « Les Indices ». Mieux à 4 ou plus.
  Personne ne sait quel objet chercher, sauf celui qui le cache. Une douzaine
  d'objets sont posés dans la map, un seul est le bon.
  À l'ouverture des portes, chaque chercheur reçoit un indice vrai, différent
  de celui des autres : couleur, matière, taille, pièce, meuble voisin...
  Seul, il ne suffit pas. Réunis, ils désignent un seul objet.
  Parlez, écoutez, mentez. Puis clique sur l'objet et va t'asseoir.
  Valider un mauvais objet coûte 35 points et bloque le clic 5 secondes. Toi
  seul le sais. Un petit objet du décor compte aussi comme une erreur.
  I tenu : relire ton indice, et ce que les autres t'ont dit.
  Sans micro : tiens A. « Mon indice » le dit pour toi, « Mentir » en dit un
  faux, préparé par le jeu. Ceux qui t'entendent ne voient aucune différence.
  Pas de thermomètre dans ce mode. Si un joueur s'en va, son indice passe à
  un autre. À deux, le bot cache.

MODE CHACUN LE SIEN
  Réglage « Mode de jeu » sur « Chacun le sien ». Mieux à 3 ou plus.
  Tout le monde cache un objet en même temps, puis cherche ceux des autres.
  Pendant que tu caches, tu ne vois et n'entends personne. Portes et tiroirs
  sont déjà ouverts : ils se refermeront, avec ton objet dedans si tu l'y as
  mis. F quand c'est caché. Ensuite tout le monde repart du salon.
  I tenu : la liste des objets, qui les a cachés, et ceux que tu as trouvés.
  Ils défilent aussi sur le présentoir du salon.
  Chercher rapporte jusqu'à 100 points, partagés entre les objets. Ce que tu
  as trouvé est acquis quand tu t'assois, et tu peux repartir chercher.
  Cacher rapporte aussi jusqu'à 100, comme dans le mode Points.
  La manche finit avec le temps, ou quand tout le monde reste assis 5 s.
  Si deux joueurs ont choisi le même endroit, le second objet est posé juste
  à côté, et son propriétaire est prévenu à l'ouverture.

TOURNER L'OBJET QUE L'ON CACHE
  Molette              tourner autour de l'axe choisi (Maj : finement)
  R                    changer d'axe : pivoter, basculer, rouler
  Clic droit maintenu  tourner librement avec la souris
  X                    remettre droit
  L'objet obéit à la pesanteur : il se pose, s'appuie ou se coince.
  Le fantôme montre où il s'arrêtera. Rouge : la raison est écrite.

ACCROCHER
  La clé, les montres, le sparadrap, les lunettes et le réveil pendent à un
  crochet, une patère ou un clou : regarde-le de près, le fantôme s'y enfile.
  Tourner l'objet change le trou ou la face. La montre passe aussi autour
  du goulot d'une bouteille.

DÉPOSER DEDANS
  Chaussures, pots, tasses, bocaux, chapeaux retournés, poches : regarde
  dedans et tourne l'objet pour qu'il entre. Il doit dépasser un peu, sinon
  le jeu refuse : « Trop au fond ».


SE PARLER
  Tiens V et parle : on t'entend jusqu'à 12 mètres, de moins en moins fort.
  L'hôte change cette distance : réglage « Portée de la voix ».
  Tiens B pour chuchoter : au-delà de 3 mètres, personne n'entend.
  Sans micro, tiens A : quelques mots tout prêts, entendus d'aussi loin.
  Personne n'entend celui qui cache pendant qu'il cache. Une fois l'objet
  révélé, tout le monde s'entend. Les éliminés se parlent entre eux.
  Échap, « Voix » : choisir le micro, l'essayer, parler sans touche, volume.
  Échap, « Joueurs » : baisser ou couper la voix de quelqu'un, chez toi seul.
  Mets un casque : sinon ton micro renvoie aux autres le son de ton jeu.


THERMOMÈTRE
  Un par joueur et par manche, pendant la recherche, hors du salon. Il marche
  8 secondes : Glacé, Froid, Tiède, Chaud, Brûlant (moins d'un mètre et demi).
  Bouge pendant qu'il marche, il suit tes pas. Personne d'autre ne sait que tu
  t'en sers. L'hôte peut en donner de 0 à 3 : réglage « Thermomètres par joueur ».


SI QUELQUE CHOSE NE VA PAS
  « Micro introuvable » ou jauge vide : dans Windows, Paramètres,
  Confidentialité, Microphone, autoriser les applications de bureau.
  « Aucune réponse de l'hôte » : vérifier l'adresse, puis le pare-feu de l'hôte.
  « Impossible d'ouvrir le port » : une autre partie tourne déjà sur ce PC.
```

Fait avec [Godot Engine](https://godotengine.org/license) (licence MIT). Polices Anton, Shrikhand et Barlow Semi Condensed, licence [OFL 1.1](https://openfontlicense.org).
