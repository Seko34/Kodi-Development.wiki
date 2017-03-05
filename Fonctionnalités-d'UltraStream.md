Les fonctionnalités actuellement présentes dans l'addon UltraStream sont les suivantes :

___
####     Choix de l'annuaire de streaming : 
Dans les paramètres de l'addon vous pouvez modifier l'annuaire de streaming utilisé. Dans ce cas, les menu de l'addon seront modifié pour correspondre à l'annuaire de streaming sélectionné. (Voir Paramètres UltraStream)
Actuellement les annuaires disponibles sont :
- DPStream (Non fonctionnel sur Kodi 16.1 ou inférieur à cause de la version de Python)
- Streamay
- Fullmoviz
- Sokrostream
- MegaStream
- XStreamingx

___

####     Lancement automatique de la vidéo ou demande de choix utilisateur :
En fonction des paramètres sélectionner, vous pouvez soit lancer directement la vidéo lorsque vous cliquez sur un lien, soit afficher une fenêtre de choix.  Les choix sont dépendant des paramètres de l'addon. ([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

___

####     Recherche automatique des metadonnées :
L'addon est capable de récupérer les metadonnées pour chaque élément (Films, Séries etc...) avant l'affichage. **Bien que cela est plus agréable visuellement, cette fonctionnalité ralenti le traitement de l'addonn.** 
Pour cela, la fonctionnalité doit être activée dans les paramètres. ([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

Dans le cas où les paramètres ne sont pas actif, alors l'addon récupère le maximum d'informations présentes sur l'annuaire de streaming sélectionné.

___

####     Historisation des videos lancés :
L'addon est capable de garder l'historique des éléments visionner afin d'afficher l'indicateur de visionnage lors de l'affichage d'une lsite de films ou épisodes.  

Pour cela, la fonctionnalité doit être activée dans les paramètres.([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

___

####     Téléchargement :
L'addon est capable de télécharger la vidéo souhaitée :
- Sur Kodi de manière synchrone : il n'est plus possible d'utiliser Kodi jusqu'à la fin ou l'annulation du téléchargement).
- Sur Kodi de manière asynchrone : le téléchargement se fait en arrière plan, il est possible d'utiliser Kodi mais cela réduit la bande passante.
- Par votre navigateur par défaut : l'adresse de téléchargement est ouverte via votre navigateur par défaut et la vidéo est donc télécharger par celui-ci.
- Par JDownloader : la demande de téléchargement est envoyé à JDownloader via votre compte MyJDownloader.

Pour cela, la fonctionnalité doit être activée dans les paramètres.([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

___

####     Recherche multi-annuaire :
L'addon est capable rechercher un film ou une série sur tous les annuaires activés. 
Pour cela, la fonctionnalité doit être activée dans les paramètres.([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

___

####     Proposition de films par Watamovie :
L'addon est capable de vous proposer un films par choix de critère.

Pour cela, la fonctionnalité doit être activée dans les paramètres.([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

> _Techniquement_: Une demande est envoyé au site Watamovie en fonction des critères sélectionnés, et l'addon affiche la proposition du site Watamovie.

___

####     Lancement de la bande annonce d'un film : 
Lorsque vous êtes sur un écran listant des films, il est possible de rechercher la bande annonce de celui-ci. Pour cela, placez vous sur le titre du film et afficher le menu contextuel (clic droit ou rester appuyer 2sec sur le bouton de sélection). Dans le menu contextuel s'affiche l'option "Bande annonce", cliquez dessus et patientez quelques secondes jusqu'au lancement de la bande annonce.

> _Techniquement_: L'addon lance le premier résultat renvoyé par la recherche sur le site de YouTube

___

####     Service UltraStream :
L'addon est capable d'exécuter un service à chaque démarrage de Kodi. Ce service va récupérer sur votre annuaire de streaming, en fonction de votre choix, des films et/ou épisodes , et les rajouter à votre bibliothèque Kodi. Cela permet d'avoir l'impression que la vidéo est présente localement mais ce n'est pas le cas. Lorsque l'on cliquera sur celle-ci une fenêtre de choix de liens sera affichées.

Pour cela, la fonctionnalité doit être activée dans les paramètres.([[Voir Paramètres UltraStream|Paramètres-UltraStream]])

> _Techniquement_: Chaque films ou épisodes seront enregistrés au format .strm avec un fichier .nfo dans le répertoire indiqué dans les paramètres. 

___

