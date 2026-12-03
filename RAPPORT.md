# TVID

Github: [Projet - TVID](https://github.com/Antrubtor/TVID-project.git)

## Groupe:
- [talvin.ackbaraly](https://cri.epita.fr/users/talvin.ackbaraly/)
- [noah.civilise](https://cri.epita.fr/users/noah.civilise/)
- [antoine.mosimann](https://cri.epita.fr/users/antoine.mosimann/)

## Instructions (dossier scripts/):
* `setup.sh` permet de télécharger les vidéos, clone le repository de mpeg2dec, appliquer le patch, compiler et générer les pgm en utilisant l'exécutable crée
* `cleanup.sh` permet de remettre le dossier dans son état initial
* `generate_patch.sh` permet de créer le fichier `mpeg2dec.patch` qui contient toutes les modifications faites sur le repository de mpeg2dec
* `apply_patch.sh` permet d'appliquer le patch crée (donc d'appliquer toutes les modifications faites)

## Questions:

### A:

1) Après avoir visualisé toutes les vidéos, s'il faut en choisir une nous utiliserons `pendulum.m2v`, vu que dans la visualisation avec VLC le K du OK ne s'affiche pas comme on l'a vu en cours, ainsi que du jaggies.
```sh
vlc -V x11 videos/elementary/pendulum.m2v
vlc -V xvideo videos/elementary/pendulum.m2v
```

2) Fait ! (`scripts/setup.sh`, PGM dans `encoded_images/pendulum/`)
```sh
./mpeg2dec/src/mpeg2dec -o pgm videos/elementary/pendulum.m2v
```

3) Par exemple pour ce pgm: `encoded_images/pendulum/0.pgm`
```
P5 # cette ligne donne le type de la structure et P5 indique que c'est un PGM
720 720 # (width) (3/2 * height)
255 # la valeur maximale pour encoder les couleurs (profondeur)
BINAIRE # chaque pixel est codé par 1 ou 2 octets selon que la valeur maximale soit strictement inférieure (1 octet), ou bien supérieure ou égale à 256 (2 octets) (source: https://fr.wikipedia.org/wiki/Portable_pixmap)
```

Structure du fichier :
* les 480 premières lignes contiennent la luma Y (720x480)
* les 240 lignes suivantes contiennent la chroma : chaque ligne contient une ligne de U (360 octets sur la moitié gauche) suivie d'une ligne de V (360 octets sur la moitié droite)

Format de l'image : résolution 720x480, profondeur 8 bits, sampling mode 4:2:0 (Y en pleine résolution, U et V divisés par 2 en largeur et en hauteur).

4) Fait ! (`src/mpeg2dec.c`, voir `patchs/mpeg2dec.patch`)

Les flags `progressive_frame`, `top_field_first`, `repeat_first_field` correspondent respectivement aux flags dans le code `PIC_FLAG_PROGRESSIVE_FRAME`, `PIC_FLAG_TOP_FIELD_FIRST`, `PIC_FLAG_REPEAT_FIRST_FIELD` qui sont définis dans `include/mpeg2.h`. On a donc rajouté les logs dans un fichier `CSV` pour chaque images dans `src/mpeg2dec.c` au moment de la fin du traitement de chaque images.

5) Fait ! (`yuv_to_rgb` dans `src/converter.py`)

L'une des premières version naïve (disponible [ici](https://github.com/Antrubtor/TVID-project/blob/17396d148d8f60ea6fd9c1c6ee8921330f19cde3/src/pgm_to_decoded_matrix.py)) fonctionnait (et fonctionne toujours pareil par principe) par :
* une fonction qui faisait une lecture en binaire du headeur, ainsi que mettre toutes les valeurs de pixel de l'image non décodés dans une matrice.
* une fonction qui permet de récupérer la valeur Y, U et V pour chaque pixels et en fait la conversion pour au final retourner une matrice décodée.
Pour faire l'application nous avons choisis d'utiliser Python pour sa simplicité, puis dans les versions futures nous avons utilisés Numpy car nous avions été confrontés à des problèmes d'optimisation...

6) Fait ! (`main.py`)
L'option `--out <dossier>` écrit chaque image en PPM dans ce dossier. Sans `--out`, les images sont affichées à l'écran.

7) Fait ! (`main.py`)

Le flag `frame_period` correspond à un élément de la struct `mpeg2_sequence_s` étant elle même dans la struct `mpeg2_info_s`. Mais comme nous avions déjà choisi le format `CSV` nous l'avons log pour chaque frame même si la valeur est la même pour toute les frames de la vidéo.

On a ajouté l'option `--pace` qui force la cadence d'affichage en images par seconde, par exemple, pour avoir 10 images par seconde :
```sh
uv run main.py encoded_images/pendulum --pace 10
```

8) Fait ! (`src/mpeg2dec.c`, voir `patchs/mpeg2dec.patch`)

9) Fait ! (`frame_duration_s` dans `main.py`)
Priorité : `--pace` si donné, sinon `frame_period` du `logs.csv`, sinon 25 ips par défaut.

10)  Fait ! (`src/converter.py` pour le bob, `main.py` pour les flags)
Chaque field est converti à ses lignes (paires pour le top, impaires pour le bottom), et les lignes manquantes sont la moyenne des voisines. En 4:2:0 entrelacé la chroma alterne aussi : pour la ligne `y`, on prend la ligne de chroma `2*(y//4)` (top) ou `2*(y//4)+1` (bottom).
On ne désentrelace que si `progressive_frame` = 0, `top_field_first` donne l'ordre, `repeat_first_field` ajoute une 3e image, et chaque image dure une demi-période de frame. Les flags peuvent être forcés avec `--progressive_frame`, `--top_field_first` et `--repeat_first_field`.

### B:

1) `ffprobe cnn.ts` nous donne cette sortie:
```
Input #0, mpegts, from 'cnn.ts':
  Duration: 00:00:29.53, start: 44414.345322, bitrate: 3118 kb/s
  Program 1
  Stream #0:0[0x1422]: Video: mpeg2video (Main) ([2][0][0][0] / 0x0002), yuv420p(tv, progressive), 544x480 [SAR 20:17 DAR 4:3], 29.97 fps, 29.97 tbr, 90k tbn, 59.94 tbc
    Side data:
      cpb: bitrate max/min/avg: 15000000/0/0 buffer size: 1835008 vbv_delay: N/A
  Stream #0:1[0x1423]: Audio: mp2 ([4][0][0][0] / 0x0004), 48000 Hz, stereo, fltp, 160 kb/s
```
Le pid du flux vidéo est `0x1422`

2) Fait ! (`scripts/setup.sh`, PGM dans `encoded_images/cnn/`)
```sh
./mpeg2dec/src/mpeg2dec -t 0x1422 -o pgm videos/ts/cnn.ts
```

3) Quand `progressive_frame` vaut:
* 1: L'image est "plus nette", sauf que de temps en temps on a des lignes comme si le fichier disait qu'il ne fallait pas désentrelacer alors que si, donc un effet de peigne.
* 0: L'image fait des sauts de haut en bas, mais est bien désentrelacée

4) `progressive_frame` dans `logs.csv` change par blocs de frames entre 0 et 1, et `top_field_first` est toujours égal à 1.
Avec `vlc -V x11 --deinterlace-mode bob videos/ts/cnn.ts`, VLC fait comme notre programme : il ne désentrelace que les frames marquées `progressive_frame = 0`. Le problème vient donc du flux : tout le contenu est entrelacé, mais une partie des frames est marquée comme progressive.

5) `progressive_sequence` vaut 0 dans toutes les vidéos : la séquence se déclare entrelacée, ce qui autorise des frames progressives ou entrelacées. Mais dans cnn, les frames marquées `progressive_frame = 1` ont un effet de peigne, donc elles sont en réalité entrelacées. L'encodeur semble avoir confondu « image codée en mode frame » (ou « image avec peu de mouvement ») avec « image progressive » : `progressive_frame` décrit la source (les deux fields capturés au même instant), pas la façon de coder l'image.

6) Si `progressive_sequence = 0`, on ignore `progressive_frame` et on désentrelace toutes les frames (comme VLC avec `--deinterlace=1`). Dans notre programme, ça revient à `uv run main.py encoded_images/cnn --progressive_frame 0`, et toute la vidéo est bien désentrelacée.

### C:

1) `ffprobe videos/ts/ctv.ts` nous donne cette sortie:
```
Input #0, mpegts, from 'ctv.ts':
  Duration: 00:02:28.86, start: 43417.464456, bitrate: 9928 kb/s
  Program 100
    Metadata:
      service_name    : 中視數位台
      service_provider: CTV
  Stream #0:6[0x3e9]: Video: mpeg2video (Main) ([2][0][0][0] / 0x0002), yuv420p(tv, progressive), 704x480 [SAR 10:11 DAR 4:3], 29.97 fps, 59.94 tbr, 90k tbn, start 43420.009967
    Side data:
      CPB properties: bitrate max/min/avg: 15000000/0/0 buffer size: 1835008 vbv_delay: N/A
  Stream #0:7[0x3ea]: Audio: mp2 ([4][0][0][0] / 0x0004), 48000 Hz, stereo, s16p, 128 kb/s, start 43419.410078
  Stream #0:5[0x3eb]: Audio: mp2 ([4][0][0][0] / 0x0004), 48000 Hz, mono, s16p, 128 kb/s, start 43419.350244
  Program 101
    Metadata:
      service_name    : 中視新聞台
      service_provider: CTV
  Stream #0:3[0x3f3]: Video: mpeg2video (Main) ([2][0][0][0] / 0x0002), yuv420p(tv, bottom first), 704x480 [SAR 10:11 DAR 4:3], 29.97 fps, 29.97 tbr, 90k tbn, start 43418.224844
    Side data:
      CPB properties: bitrate max/min/avg: 15000000/0/0 buffer size: 1835008 vbv_delay: N/A
  Stream #0:4[0x3f4]: Audio: mp2 ([4][0][0][0] / 0x0004), 48000 Hz, stereo, s16p, 128 kb/s, start 43418.306222
  Program 102
    Metadata:
      service_name    : 中視綜藝台
      service_provider: CTV
  Stream #0:1[0x3fd]: Video: mpeg2video (Main) ([2][0][0][0] / 0x0002), yuv420p(tv, bottom first), 704x480 [SAR 10:11 DAR 4:3], 29.97 fps, 29.97 tbr, 90k tbn, start 43417.590867
    Side data:
      CPB properties: bitrate max/min/avg: 15000000/0/0 buffer size: 1835008 vbv_delay: N/A
  Stream #0:2[0x3fe]: Audio: mp2 ([4][0][0][0] / 0x0004), 48000 Hz, stereo, s16p, 128 kb/s, start 43417.464456
  Program 150
    Metadata:
      service_name    : Gemstar
      service_provider: CTV
  Stream #0:8[0x5dd]: Unknown: none ([13][0][0][0] / 0x000D), start 43417.464456
  Stream #0:9[0x5de]: Unknown: none ([13][0][0][0] / 0x000D), start 43417.464456
  No Program
  Stream #0:0[0x12]: Data: epg, start 43417.464456
```
Les programmes vidéo sont 100, 101 et 102. Le PID du 3e flux vidéo est `0x3fd`.

2) Fait ! (`scripts/setup.sh`, PGM dans `encoded_images/ctv3/`)
```sh
./mpeg2dec/src/mpeg2dec -t 0x3fd -o pgm videos/ts/ctv.ts
```
Ici `progressive_frame` alterne entre 0 et 1 sur certaines périodes, par contre `progressive_sequence` est correcte dans ce cas. Donc `uv run main.py encoded_images/ctv3 --progressive_frame 0` corrige les problèmes.

3) Pendant l'effet spécial sur le gâteau, quand on regarde field par field, l'image avance puis recule un peu à chaque frame : on dirait que la fille fait des allers-retours avec une crêpe dans sa poêle. Le reste de la vidéo avance normalement. Au montage, l'effet a dû être rendu puis ré-entrelacé avec le mauvais ordre de fields, alors que le flux est bottom field first.

4) Avec la question C)1) on peut voir que le PID du premier flux vidéo est `0x3e9`

5) Fait ! (`scripts/setup.sh`, PGM dans `encoded_images/ctv1/`)
```sh
./mpeg2dec/src/mpeg2dec -t 0x3e9 -o pgm videos/ts/ctv.ts
```
Ici les flags sont fiables : on lance simplement `uv run main.py encoded_images/ctv1`.

6) Contrairement aux autres vidéos, `repeat_first_field` vaut parfois 1 et `top_field_first` change d'une frame à l'autre. On a l'impression que sur les images progressives, ces deux flags suivent un motif qui se répète : (`top_field_first`, `repeat_first_field`) = (0,0), (0,1), (1,0), (1,1).

### D:

1) Fait ! (`adaptive` dans `src/converter.py`, options `--deinterlace_mode` et `--threshold` dans `main.py`)
```sh
uv run main.py encoded_images/ctv3 --deinterlace_mode adaptive --threshold 10
```

2) C'est sur les parties fixes de l'image qu'on voit le plus la différence : le logo GTV, le titre incrusté et le décor derrière la personne qui présente. En bob, ces zones sont en escalier et tremblent de haut en bas d'une image à l'autre, parce que chaque image n'a que la moitié des lignes. Avec le désentrelaceur adaptatif, ces zones passent en weave (on récupère les vraies lignes du field précédent et l'image redevient nette et stable).

3)
```sh
vlc -V x11 --program=102 --deinterlace-mode x videos/ts/ctv.ts
```
Sur le logo et le titre, VLC en mode X donne à peu près le même résultat que nous. La différence se voit sur les bords qui bougent. VLC est plus lisse, alors que chez nous les bords en diagonale restent un peu en escalier, car dans les zones en mouvement on fait une simple moyenne des lignes voisines.
