Nous avons utilisé trois langages: PHP, pour la partie serveur, JAVASCRIPT (nodejs) pour la partie objet, et Python pour la partie afficheur e-Ink.

L'objet, équipé d'une caméra, et connecté au wifi d'un smartphone, va envoyer en base64 les images prises à un script PHP (template wordpress detect.php).

En PHP, on va d'abord vérifier que la requête $_POST contient une image (file) et une clé API ($key).
Si c'est le cas, alors on va soumettre l'image à Google Vision API, qui va renvoyer des LABELS, c'est à dire un ensemble de mots-clé qui la décrivent, classés par probabilité.

L'API renvoie également les couleurs et d'autres métas données que nous n'utilisons pas.
Si parmi les labels renvoyés par Google Vision API figurent 'INSECT' ou 'PLANT', alors l'image est validée: dès lors on la copie dans la bibliothèque de médias de wordpress avec la fonction wordpress wp_insert_attachment() https://codex.wordpress.org/Function_Reference/wp_insert_attachment, et on l'associe à l'utilisateur qui correspond à la clé API correspondante.
Si l'image n'est ni un insecte, ni une plante, c'est à dire si dans le tableau renvoyé par Google Vision API, ne figure ni "Plant" ni "Insect" alors l'image n'est pas validée, et le processus s'arrête là, l'utilisateur peut alors recommencer.

Au passage, on envoie à l'objet (en réponse à la requête $_POST) un tableau JSON qui contient les labels, de manière à pouvoir les afficher sur l'écran de l'objet, et indiquer ainsi à l'enfant les mots-clés associés à sa découverte.

Le processus est illustré ici : https://github.com/eartsupbdx/naventure/blob/master/docs/algo_schema.pdf

Le fichier PHP et les fonctions utilisées sont visibles ici : https://github.com/eartsupbdx/naventure/blob/master/htdocs/naventure/detect.php

L'application nodejs sur le RPI zéro est documentée ici : https://github.com/eartsupbdx/naventure/tree/master/naventure_pi_app

Utiliser Google Vision API n'a pas été une mince affaire, car la procédure d'authentification, qui commence par la création d'un compte de service, et la génération d'une clé JSON a été assez complexe à comprendre.

Création du projet dans Google Cloud : 

![](https://github.com/eartsupbdx/naventure/blob/master/docs/01-creation_projet_cloud.png)

Activation de l'API : 

![](https://github.com/eartsupbdx/naventure/blob/master/docs/02-activation_api_vision.png)

Création du compte de service et restriction des requêtes : 

![](https://github.com/eartsupbdx/naventure/blob/master/docs/03-creation_api_key_.png?raw=true)



