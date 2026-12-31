# Cache-cache d'objets

Jeu entre amis pour Windows, version d'essai. Un joueur cache un petit objet, les autres le cherchent sans se faire repérer.

## [Télécharger le jeu (290 Mo)](https://github.com/Julien-IA77/cache-cache/releases/latest/download/CacheCache-windows.zip)

1. Extrais le zip, puis double-clique sur `CacheCache.exe`. Rien à installer.
2. Si Windows affiche un avertissement : « Informations complémentaires », puis « Exécuter quand même ». Le jeu n'est pas signé.
3. Tape l'adresse qu'on t'a donnée, et le mot de passe s'il y en a un, puis « Rejoindre ».

Tout le monde doit avoir la même version. Ce lien donne toujours la dernière.

## Notice complète

```text
CACHE-CACHE D'OBJETS (nom provisoire), version d'essai

Un joueur cache un petit objet. Les autres savent lequel chercher.
Il est annoncé au début de la manche. Pour le revoir, il faut aller au
présentoir du salon. Quand tu l'as trouvé, clique dessus : toi seul le sais. Va ensuite
t'asseoir au salon pour prendre ton rang, l'air de rien. On peut aussi
s'asseoir sans avoir trouvé, pour tromper les autres.

Première vraie map : Le Dernier Verre, un bar avec mezzanine, cuisine,
réserve, toilettes et ruelle. Les portes et les tiroirs s'ouvrent : on peut
cacher l'objet dans un tiroir et le refermer. Certains petits objets se
ramassent, se poussent et se lancent.

Mets le son : on entend les pas, les portes et les fauteuils des autres.
Accroupi, on fait très peu de bruit. Les volumes sont dans « Options ».
Ce que tu trouves ne sonne que chez toi.

Au menu, choisis ton animal et la couleur de son vêtement. On peut aussi en
changer au salon : Échap, « Joueurs ». Une couleur par joueur.


LANCER
  Garde CacheCache.exe où tu veux et double-clique dessus. Rien à installer.
  Windows peut afficher « Windows a protégé votre ordinateur », car le
  fichier n'est pas signé : « Informations complémentaires », puis
  « Exécuter quand même ».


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
  donne son adresse publique. Ce cas n'a pas encore été essayé.
  Serveur dédié : tape son adresse et le mot de passe qu'on t'a donnés. Rien
  d'autre à installer. Le premier entré mène la partie : réglages, joueurs
  simulés et lancement sont dans son menu Échap. S'il part, le suivant mène.


TOUCHES (elles se changent dans « Options », « Touches »)
  ZQSD            marcher (WASD sur un clavier anglais)
  Maj             courir
  Ctrl            s'accroupir
  Espace          sauter
  1, 2, 3, 4      gestes : pointer, hausser les épaules, applaudir, fouiller
  T               thermomètre : il dit si tu es près ou loin de l'objet
  V               tenir pour parler
  Clic gauche     poser l'objet, ou confirmer l'objet visé
  Clic droit      reprendre l'objet posé, ou lancer ce que l'on tient
  F               c'est caché, laisser entrer les chercheurs
  E               ouvrir ou fermer, ramasser ou poser, s'asseoir, se lever
  Échap           menu et réglages
  F11             plein écran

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


SE PARLER
  Tiens V et parle : on t'entend jusqu'à 12 mètres, de moins en moins fort.
  L'hôte change cette distance : réglage « Portée de la voix ».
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
