Les lecteurs les plus attentifs auront remarqué que nous sommes passés d'un projet (ie. la poursuite d'une idée plus ou moins établie) à une action, c'est-à-dire une entreprise destinées à produire des résultats dans-le-monde.

Des trois [prototypes](https://github.com/SmartPLU/PoCSmartPLU/wiki/%23-Journal-du-projet-SmartPLU-2017-2018#f%C3%A9vrier-2019--fin-de-la-saison-01-et-lancement-de-la-saison-02), c'est la fourniture d'un moyen d'évaluer la mise en oeuvre d'une politique publique, ici l'urbanisme, qui a le plus convaincu. Le fait qu'il exploite peu l'IA et qu'il restera, au moins à ce stade, interne à l’État, est un facteur de sérénité face à l'incapacité générale d'évaluer réellement la qualité de production à base d'IA.
Les deux autres traitements étant à coût marginal, leur industrialisation a été également décidée. Ces travaux ont été confiés à la société NUMEN, déjà à l’œuvre l'année dernière.

## Le contenu de l'industrialisation en 2019
Il s'agit de traiter, pour les passer en XML, l'ensemble des PLU en stock sur le Géoportail de l'urbanisme d'ici l'automne puis de traiter chaque semaine les nouveaux dépôts au fil de l'eau.
Une base de données nationale et interrogeable des PLU (que nous appelerons _BasedesPLU_ faute de mieux), liant notamment les scans des PLU - illustrations comprises - et le XML, donc les résultats des requêtes, sera accessible aux services de l’État intéressés.
Environ 5000 PLU seront ainsi traités d'ici fin 2019 (1/3 des PLU français).

En même temps, deux flux de données seront produits, le premier permettant de produire les fiches de constructibilité et le second permettant d'alimenter SimPLU (voir la [vidéo](https://youtu.be/sohYmbd0TiI) pour ces deux sujets). Ces flux seront des données ouvertes, comme les xml source.

## une nouvelle étape : PoC SmartPLU Saison 2
Il a été décidé de poursuivre les travaux d'exploration de l'apport du machine learning en urbanisme sur deux autres objets : les opérations d'aménagement et de programmation (OAP), nouveauté du code de l'urbanisme de 2015, et les servitudes d'utilités publiques en commençant par PM1 (risques naturels) et AC2 (sites protégés). 4410 OAP, 1345 SUP de type AC2 et 3091 SUP de type PM1 ont été extraites.

A suivre!

## Octobre 2019 : premiers résultats : une vue sur les OAP
[Première vidéo](https://youtu.be/U_cBczRMdww) (5'15") sur ce que nous pouvons dire des OAP traitées dans le cadre de la Saison 2 de la Preuve de concept SmartPLU. A partir du [thésaurus](https://github.com/SmartPLU/Ontologies/blob/master/oap-thesaurus.html) des 500 termes les plus utilisés, quelles priorités semblent se dessiner et à quoi les tous premiers termes se raccrochent-ils?
Si l'on écarte les termes génériques liés à la procédure elle-même, on trouve dans les dix premiers termes "espace" (158 814 contextes), "réservation" (134 355), voie (105 570), "logement" (95 156) puis "eau" (91 805), au 8ème rang.
Ecartant ceux qui sont des déclinaisons d'un terme déjà vu, nous trouvons ensuite quelques termes remarquables trouvés dans une fourchette de 33 000 à 19 000 contextes : "haie" (28ème rang), "environnement" (40è), "déplacement" (46è), "proximité (48è), "façade" (54è), "mixité" (63è) et "patrimoine" (88è).

L'analyse via Embedding projector fait apparaitre, pour les logements, des valeurs de dimensions (douzaine, vingtaine etc.) liés par exemple à des surfaces (SHON, hectares...). Pour l'eau, elle montre qu'il s'agit de la gestion de l'eau potable et des eaux usées.
Nul doute que les urbanistes sauront approfondir ces résultats partiels.

### Première vue sur les servitudes d'utilité publique PM1 (Plans de prévention des risques naturels)
Appliquant la même méthode à partir des [500 termes les plus utilisés](https://github.com/SmartPLU/Ontologies/blob/master/pm1-thesaurus.html) dans les SUP PM1, j'ai produit la [vidéo publiée ici](https://youtu.be/c6c14VrdKcQ) (5'10").
Les dix premiers termes comprennent "eau" et "inondation" (plus de 139 000 contextes), puis "zone" (plus proche du mot "bleu", ie. construction sous condition, que du mot "rouge", ie. interdiction, puis cote (traité comme "côte" par l'algorithme, si vous utilisez Embedding projector) et "bâtiment".
On trouve ensuite une dizaine de termes administratifs, sans doute en raison du caractère contraignant d'une telle servitude. Puis apparaissent des termes qui semblent montrer les cibles prioritaires des autorités : "activité" (56 127 contextes, 14è rang), "équipement", "protection" et "produit" (manifestement : toxique et/ou polluant).
Plus loin, nous trouvons "ouvrage" (40è rang), "mouvement" (de terrain, 68è), "implantation" (73è) et "matériau" (89è).
Je me suis arrêté au 100è rang. Toutefois, une rapide analyse via Projector Tenserflow (selon la méthode expliquée [vidéo publiée ici](https://www.youtube.com/watch?v=uFm-9EU590w&feature=youtu.be)) montre un bras de termes  spécifiques au retrait-gonflement des argiles, deuxième risque naturel en France.

### Servitudes AC2 "relatives aux sites inscrits et classés"
Je ne propose pas de vidéo : le [thésaurus des 500 termes les plus utilisés](https://github.com/SmartPLU/Ontologies/blob/master/ac2-thesaurus.html) pour les SUP AC2 est essentiellement normatif, quoiqu'il montre quelques curiosités (beaux-arts n'est cité que dans 496 contextes et se situe au 71 ème rang, architecture dans 61 contextes au 253ème rang...). Le terme "patrimoine" est au-delà du 500ème rang et fortement associé au terme "gestion". Nous sommes dans la procédure de gestion telle qu'elle apparaît dans un arrêté règlementaire.

## Décembre 2019 : livrables de la PoC SmartPLU S02
Les thésaurus étaient déjà publiés sur ce github, voir ci-dessus.
Nous publions aujourd'hui d'autres résultats : 
- les travaux ont confirmé que les PLU issus de la loi ALUR sont bien traitables selon le processus mis au point pour les PLU d'avant 2016. La fiche de constructibilité va donc être étendue à tous les PLU. Un prototype a été livré, il est en cours d'évaluation. 
- les OAP et les PM1 vont pouvoir l'enrichir. Néanmoins, les servitudes sur le Géoportail de l'urbanisme étant le plus souvent des arrêtés (préfectoraux les plus souvent), ils sont pauvres en règles. Il faudra voir avec les gens du métier de l'urbanisme comment cela pourrait être exploité.
- les fichiers .tsv de données produits par Tensorflow et exploitables via Projector Tenserflow (voir 13 ligne plus haut) pour les [OAP](https://github.com/SmartPLU/root/tree/PoCSmartPLU/oap-tensor), les [PM1](https://github.com/SmartPLU/root/tree/PoCSmartPLU/pm1-tensor) et les [AC2](https://github.com/SmartPLU/root/tree/PoCSmartPLU/ac2-tensor).
- les fichiers .xml des "[nouveaux PLU](https://github.com/SmartPLU/root/blob/PoCSmartPLU/plu-xml.zip)", des [OAP part 1](https://github.com/SmartPLU/root/blob/PoCSmartPLU/oap-xml_part1.zip) et [OAP Part 2](https://github.com/SmartPLU/root/blob/PoCSmartPLU/oap-xml_part2.zip), des [PM1 Part 1](https://github.com/SmartPLU/root/blob/PoCSmartPLU/pm1-xml_part1.zip) et [PM1 Part 2](https://github.com/SmartPLU/root/blob/PoCSmartPLU/pm1-xml_part2.zip) ainsi que des [AC2](https://github.com/SmartPLU/root/blob/PoCSmartPLU/ac2-xml.zip) traités dans le cadre de cette PoC S02 sont en ligne.
NB : les fichiers .xml des OAP et PM1 sont volumineux, d'où leur publication en deux paquets ici.
 
