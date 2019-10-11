# Les résultats de SmartPLU Saison 1
Quatre lots ont été convenus. Leurs livrables sont indiqués à leur suite.
## 1- la structuration du XML.
Livrable : [fichiers XML](https://upload.numenservices.fr/pydio_public/2123c6) et [fichiers .tsv](https://github.com/SmartPLU/root/blob/PoCSmartPLU/Embeddings_ZONES_URBAINES.zip) (pour exploitation sous Tensorflow, par exemple)  du 16 mai qui ont servi de base à tous les autres points.
Les fichiers XML sont diffusés par département.
## 2- un environnement pour le thésaurus extrait des PLU.
Livrable : le [thésaurus](https://github.com/SmartPLU/Ontologies/blob/master/extraction_all_zones.html) des 500 termes les plus utilisés et la visionneuse de NUMEN (en accès restreint sur un de leurs outils internes pour cette POC).
## 3- l’étude de similarité entre les PLU. 
Livrables : l’[étude technique](https://github.com/SmartPLU/root/blob/PoCSmartPLU/Rapport_technique_SmartPLU.pdf) du 25/06 et les [fichiers .tsv](https://github.com/SmartPLU/root/blob/PoCSmartPLU/180925.zip). Les fichiers résultats sont consultables sur la plateforme TensorFlow : [https://plu.numen.teklia.com/Proximity/](https://plu.numen.teklia.com/Proximity/)
## 4- l’extraction des valeurs pour calculer un modèle 3D à la parcelle
Il s'est agit, finalement, d'alimenter un projet de l'[IGN](http://www.ign.fr) [SimPLU](https://github.com/SimPLU3D/simplu3D) sur le modèle de [CartoPLU+](https://github.com/SmartPLU/root/blob/PoCSmartPLU/Guide_CartoPLU%2B_25012017.pdf). Ce projet calcule le plus grand volume constructible à la parcelle. Merci à l'[IAU](https://www.iau-idf.fr/) et à la [DRIEA](http://www.driea.ile-de-france.developpement-durable.gouv.fr/) pour leur aide qui nous a permis d'entraîner notre machine.
Livrables : la seconde [étude technique](https://github.com/SmartPLU/root/blob/PoCSmartPLU/Rapport_technique_PLU_part2_180927.pdf), du 27/09,  le [fichier .csv](https://github.com/SmartPLU/root/blob/PoCSmartPLU/180913.zip) construit manuellement pour l’entraînement de l’algorithme et la [table](https://github.com/SmartPLU/root/blob/PoCSmartPLU/SmartPLU-data4Simplu.csv) livrée à l’IGN.
## Vers fiche de constructibilité à la parcelle
Cet élément n'était pas imaginé au départ mais s'est imposé de lui-même. Un [prototype](https://github.com/SmartPLU/root/blob/PoCSmartPLU/PLU_FicheConstructibilit%C3%A9_prototype_v1.1.zip) de fiche de constructibilité "à la parcelle" est téléchargeable. Il montre ce qui serait proposable comme service à partir des données extraites du Géoportail de l'urbanisme.

## Reste à faire :
La production par l'IGN des volumes constructibles sur quelques villes tests (merci à lui!);
Une vidéo pédagogique pour expliquer de quoi nous parlons.
## Pour en savoir plus : lire le [journal](https://github.com/SmartPLU/PoCSmartPLU/wiki/%23-Journal-du-projet-SmartPLU-2017-2018) du projet SmartPLU.