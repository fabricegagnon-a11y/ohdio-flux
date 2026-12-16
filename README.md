# Flux RSS OHdio

Flux RSS des émissions de Radio-Canada Première, générés pour être écoutés dans Pocket Casts. Les fichiers XML sont hébergés ici, sur GitHub Pages ; les fichiers audio restent sur les serveurs de Radio-Canada.

## Les flux

| Émission | Fichier |
|---|---|
| Aujourd'hui l'histoire | `aujourd-hui-l-histoire-3855.xml` |
| Aujourd'hui l'histoire — Archives | `aujourd-hui-l-histoire-archives.xml` |
| La journée est encore jeune | `la-journee-est-encore-jeune-9887.xml` |
| L'histoire (est encore jeune) | `lhistoire-est-encore-jeune-14021.xml` |
| Pouvez-vous répéter la question ? | `humour-quiz-jeu-pierre-brassard-7791.xml` |
| Les pires moments de l'histoire | `pires-moments-histoire-charles-beauchesne-humoriste-7135.xml` |
| L'histoire en personne | `lhistoire-en-personne-13040.xml` |
| Hors des ondes | `hors-des-ondes-avec-patrice-roy-13843.xml` |
| Contact — avec Stéphan Bureau | `contact-stephan-bureau.xml` |

Adresse des flux : `https://fabricegagnon-a11y.github.io/ohdio-flux/<fichier>.xml`

## Mise à jour automatique

Les flux sont mis à jour automatiquement, plusieurs fois par jour, par une tâche GitHub Actions (`.github/workflows/mise-a-jour-quotidienne.yml`) qui lance `rcrss.py` à des heures calées sur la publication de chaque émission (heure de Toronto) : 7 h 15 tous les jours, 11 h 30 le dimanche, 14 h 00 le samedi, 14 h 45 et 15 h 30 du lundi au vendredi, 18 h 45 du lundi au jeudi et 21 h 45 le vendredi. Le programme (`rcrss.py`, `emissions.txt`) et son cache (`cache.json`) sont dans ce dépôt. Le flux des archives est régénéré chaque jour lui aussi : Pocket Casts n'affichant que les 1 000 épisodes les plus récents d'un balado, il contient tous les épisodes d'Aujourd'hui l'histoire sauf ces 1 000-là, de sorte qu'aucun épisode ne devienne jamais inaccessible.

Chaque flux déclare le concentrateur WebSub de Google (lien `atom:hub`) : après chaque mise à jour, la tâche prévient le concentrateur, qui avertit aussitôt les agrégateurs abonnés (Pocket Casts) — les nouveaux épisodes apparaissent sans attendre la prochaine vérification périodique.

Quand Radio-Canada rediffuse un épisode déjà présent dans un flux, le programme ajoute un item distinct intitulé « Rediffusion : … », daté du jour de la rediffusion : l'épisode réapparaît donc comme une nouveauté dans Pocket Casts, sans toucher à l'item d'origine.

Le flux `contact-stephan-bureau.xml` fait exception : *Contact*, avec Stéphan Bureau, n'est pas un balado OHdio mais un balado hébergé chez Omny, dont le flux officiel est plafonné aux 100 épisodes les plus récents. Le programme reconstruit le catalogue complet (depuis janvier 2023) à partir de l'API publique d'Omny, avec les mêmes GUID que le flux officiel ; il est régénéré par la même tâche, en même temps que les flux OHdio.
