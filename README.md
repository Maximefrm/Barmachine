# La Barmachine 🍹

Machine à cocktails automatique du Devinci FabLab.

Site : https://maximefrm.github.io/Barmachine/

| Page | Contenu |
|---|---|
| [`/`](https://maximefrm.github.io/Barmachine/) | Accueil du projet |
| [`/modele-3d/`](https://maximefrm.github.io/Barmachine/modele-3d/) | Modèle 3D complet de la machine (versions V1 à V6) |
| [`/pompe/`](https://maximefrm.github.io/Barmachine/pompe/) | Pompe péristaltique (NEMA17, tube 4×6), versions V4 |

## Mettre à jour un modèle

- Pompe : déposer le nouveau modèle (glTF au format `.gltf.json`, données intégrées) dans `pompe/modeles/` et ajouter une entrée dans `pompe/versions.json`
  (la plus récente en premier). Les modèles sont générés par le script CadQuery `pompe_v4.py`.
- Modèle complet : remplacer `modele-3d/index.html`.

Le site est publié par GitHub Pages depuis la branche `main`, à la racine.
