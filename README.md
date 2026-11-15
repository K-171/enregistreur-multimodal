# Enregistreur en ligne — commande par la voix, le geste et le regard

Page web de la campagne d'enregistrement du projet d'expertise (ENSAM Meknès, GEM-DI) :
**https://k-171.github.io/enregistreur-multimodal/**

Le participant ouvre le lien sur un ordinateur avec webcam et micro, entre son code (W01…),
fait la séance (≈ 15 min) puis envoie le fichier `.zip` téléchargé.

- La reconnaissance (MediaPipe) tourne dans le navigateur ; la page ne garde que des points
  (main, yeux, tête) et le son, **jamais la vidéo**, et n'envoie rien sur Internet.
- Ce dépôt ne contient que la page et les plans des séances : **aucune donnée de participant**.

Les sources, l'outil qui produit `seances.json` (`tools/page_enregistrement.py`) et l'import des
`.zip` (`tools/importer_seances_web.py`) sont dans le dépôt du projet ; la page est copiée ici
depuis `web/enregistreur/`.
