Cette page décrit les différents paramètres de l'addon UltraStream et leurs impacts.
___

## Onglet Général

#### Source principale :

Ce paramètre est une liste déroulante des différents annuaires de streaming disponible et sélectionnable. 
Les annuaires actuellement disponibles sont :
- DPStream (Non fonctionnel sur Kodi 16.1 ou inférieur à cause de la version de Python)
- Streamay
- Fullmoviz
- Sokrostream
- MegaStream
- XStreamingx

En fonction de l'annuaire choisi, le menu principal et les sous menu (Films, Séries, etc...) changent et s'adaptent à l'annuaire sélectionné.

#### Afficher les liens dans une fenetre :

Lorsque ce paramètre est activé alors la liste des liens disponibles sont affichés dans une fenêtre modale. Dans ce cas, si on lien est sélectionné et qu'il n'est pas valide alors la fenêtre s'affiche à nouveau en renseignant la notion "[KO]" à droite du lien. Cela permet d'identifier quels sont les liens non valides. Par contre cette information n'est pas historisé : si la fenêtre est fermée puis réouverte les notions "[KO]" ne sont plus affichés.

Si ce paramètre n'est pas activé alors la liste des liens sont affichés comme une liste standard dans Kodi. Si un lien sélectionné ne fonctionne pas, il n'y aura pas de notion "[KO]" à droite du lien.

#### Ne pas afficher les liens CAM :

Lorsque ce paramètre est activé alors dès que l'addon identifie des liens vers des vidéos de qualité moindre alors les liens ne sont pas affichés.

> _Techniquement_: Les qualités filtrés sont de type CAM / SCREENER.

#### Lancer la lecture automatiquement :

Lorsque ce paramètre est activé, dès que l'on clique sur un lien de streaming, l'addon tente de lancer directement la vidéo.
Lorsque ce paramètre est désactivé, dès que l'on clique sur un lien de streaming, l'addon affichera une liste de choix. Les choix sont :
- "Lire" => Pour lancer la vidéo. Si un lien ne peut être exécuté dans Kodi, ce choix n'est pas affiché.
- "Ouvrir dans le navigateur" => Pour ouvrir le lien sur votre navigateur par défaut. Ce choix est disponible seulement si le paramètre "Activer le navigateur Web" est activé.
- "Télécharger" => Pour lancer le téléchargement. Ce choix est disponible seulement si le paramètre "" est activé.

Si aucun choix n'est possible, une notification indiquant que le lien est invalide est affichée.

#### Activer le navigateur Web :

Ce paramètre est activable seulement si le paramètre "Lancer la lecture automatiquement" n'est pas activé.
Dans ce cas, si le paramètre "Activer le navigateur Web" est activé, il offre la possibiltié d'ouvrir le lien de streaming sur son navigateur Web par défaut.

#### Naviguateur Web a utiliser pour android & Naviguateur Web a utiliser pour Real-debrid

Ces paramètres sont activables seulement si le paramètre "Lancer la lecture automatiquement" n'est pas activé.
Ces paramètres permettent d'indiquer sur quel navigateur ouvrir le lien lorsque nous somems sur une plateforme *Android seulement*.
Les navigateurs possibles sont :
- Android Browser
- Firefox
- Chrome
- Opera
- Opera for TV

Il est donc nécessaire que le navigateur choisi soit installé via le PlayStore.

Le paramètre "Naviguateur Web a utiliser pour Real-debrid" permet de choisir un autre navigateur lorsque le lien est un lien débridé par Real-Debrid.

#### Recuperation des informations

Ce paramètre permet d'indiquer si l'addon doit récupérer les métadonnées (synopsis, notation, pochette, acteurs etc...) des éléments. Attention la recherche des métadonnées ralentit l'affichage des éléments. 
Pour activer ce paramètre il est nécessaire de choisir la source d'informations sur laquelle récupérer les métadonnées. Les sources disponibles sont :
- TheMovieDb.org
- Metahandler (Module Kodi pour récupérer les métadonnées, il est préférable d'utiliser cette source)

Si la valeur "Metahandler" est sélectionné alors un nouvel élément dans le menu "Paramètre" sera disponible afin de paramétrer le module "Metahandler".

Pour désactiver ce paramètre il faut choisir la valeur *None*.

#### Nombre de thread pour recuperer les informations (Default: 1)

Ce paramètre est disponible seulement si le paramètre "Recuperation des informations" est actif (différent de *None*).
Ce paramètre permet d'indiquer combien de traitement parallèle sont lancés pour récupérer les métadonnées. Par défaut, nous lancons qu'un seul traitement (cela est préconisé). Mettre une valeur supérieur à 1 accélère le traitement. Néanmoins attention, il y a généralement autorisé de récupérer des métadonnées en nombre limité par seconde en fonction de la source choisi dans le paramètre "Recuperation des informations".

#### Type d historique

Ce paramètre permet d'activé l'historisation des vidéos visionnées.
Il y a 2 valeurs possibles :
- Xml => L'historisation est sauvegardé dans un fichier xml. Cette option est la plus simple mais si le fichier est corrompue, la fonctionnalité est désactivée.
- SqlLite => L'historisation est sauvegardé dans une base de donéne SqlLite. Cette option est la plus fiable et préconisée.

Pour désactiver ce paramètre il faut choisir la valeur *None*.

___

## Onglet Paramètre de téléchargement

Cet onglet permet de paramétrer et activer les fonctionnalités liées au téléchargement.

#### Module de telechargement

Ce paramètre permet d'activer le téléchargement des videos par l'addon.
Il y a plusieurs valeurs possibles pour l'activation de cette fonctionnalité :
- Basic => Le téléchargement sera réalisé de manière synchrone. Il n'est plus possible d'utiliser Kodi jusqu'à la fin ou l'annulation du téléchargement).
- Asynchrone/Avance => Le téléchargement sera réalisé de manière asynchrone, la progression est affiché tel une notitifaction. Il est possible d'utiliser Kodi mais cela réduit la bande passante.
- Par navigateur => Le téléchargement est réalisé par votre navigateur web par défaut.
- JDownloader =>  La demande de téléchargement est envoyée à JDownloader via votre compte MyJDownloader.

Pour désactiver ce paramètre il faut choisir la valeur *None*.

#### Repertoire de telechargement

Ce paramètre permet d'indiquer le répertoire dans lequel sera téléchargé le fichier dans le cas d'un téléchargement "Basic" ou "Asynchrone/Avance", il est nécessaire de choisir 
Ce paramètre est donc disponible si le paramètre "Module de telechargement" est égal à "Basic" ou "Asynchrone/Avance"

#### MyJD Email

Ce paramètre permet d'indiquer l'adresse email de votre compte MyJDownloader dans le cas d'un téléchargement "JDownloader".
Ce paramètre est donc disponible si le paramètre "Module de telechargement" est égal à "JDownloader"

#### MyJD Mot de passe

Ce paramètre permet d'indiquer le mot de passe de votre compte MyJDownloader dans le cas d'un téléchargement "JDownloader".
Ce paramètre est donc disponible si le paramètre "Module de telechargement" est égal à "JDownloader"

#### MyJD Device

Ce paramètre permet d'indiquer le dispositif de votre compte MyJDownloader dans le cas d'un téléchargement "JDownloader".
Ce paramètre est donc disponible si le paramètre "Module de telechargement" est égal à "JDownloader"

#### Repertoire temporaire

Ce paramètre permet d'indiquer le répertoire temporaire de téléchargement dans le cas d'un téléchargement "Asynchrone/Avance". Dans ce type de téléchargement le fichier est d'abord téléchargé dans un répertoire temporaire, puis une fois terminé, il est déplacé dans le répertoire final renseigné dans le paramètre "Repertoire de telechargement"
Ce paramètre est donc disponible si le paramètre "Module de telechargement" est égal à "Asynchrone/Avance"


## Onglet Recherche

Cet onglet permet de paramétré les fonctionnalité liée à la recherche.

### Recherche

#### Utiliser la recherche globale

Ce paramètre permet d'ajouter dans les menus "Films" et "Series", un nouvel élément de recherche globale : c'est-à-dire que l'addon lancera une recherche sur tous les annuaires de streaming activés et affichera l'ensemble des résultats.
Chaque élément retourné est unique. S'il y a un élément est disponible sur plus d'un annuaire, alors il n'est affiché qu'une seule fois. Peu importe les liens d'un annuaire, il est en effet possible d'afficher les liens des autres annuaires en cliquant sur "*Plus de liens*"

#### Afficher seulement la recherche globale

Ce paramètre permet d'afficher seulement la recherche globale dans les menus "Films" et "Series". La recherche simple ne sera plus affichée si ce paramètre est actif. Sinon les é types de recherches seront affichées dans les menus.

Ce paramètre est actif seukement si le paramètre "Utiliser la recherche globale" est actif.

### Watamovie

#### Activer la recherche Watamovie

Ce paramètre permet d'activer la recherche Watamovie. Lorsque ce paramètre est actif, le menu "Recherche Watamovie" est rajotué au menu "Films". Lorsque vous utilisez la "Recherche Watamovie", une fenêtre s'affiche est demande vos critères de recherche. Une fois les critères sélectionnés, il suffit de cliquer sur le bouton "Rechercher" de la fenêtre. Une nouvelle fenêtre s'affiche avec une proposition de film. 
Si le film ne vous convient pas, il suffit de cliquer sur le bouton "Un autre film". Dans le cas contraitre, en validant le film, l'addon iran chercher sur tous les annuaires de streaming les liens disponibles pour le film sélectionné.


#### Utiliser le skin Estuary

Ce paramètre permet d'utiliser le skin "Estuary" pour l'affichage de la fenêtre de recherche Watamovie.

Ce paramètre est actif seulement si le paramètre "Activer la recherche Watamovie" est actif.

## UltraStream Services

Cet onglet permet d'activer et paramétrer le service UltraStream : ce service va récupérer sur votre annuaire de streaming, en fonction de votre choix, des films et/ou épisodes , et les rajouter à votre bibliothèque Kodi. Cela permet d'avoir l'impression que la vidéo est présente localement mais ce n'est pas le cas. Lorsque l'on cliquera sur celle-ci une fenêtre de choix de liens sera affichées.

#### Activer le service

Ce paramètre permet d'activer le service UltraStream. S'il est activé, le service UltraStream sera exécuté à chaque démarrage de l'application.

#### Actif pour les films

Ce paramètre permet d'activer le service UltraStream pour les films. S'il n'est pas activé, aucune récupération de films ne sera réalisée. Ce paramètre vient en complément du paramètre "Activer le service".

Ce paramètre est actif seulement si le paramètre "Activer le service" est actif.

#### Module des films

Ce paramètre permet de choisir le module utilisé pour récupérer les films. Le choix disponible sont dépendant de l'annuaire sélectioné dans le paramètre "Source principale" (Onglet Principal). Globalement, les valeurs peuvent être :
- Derniers films
- Films les plus vus
- Les films de la semaine
- Les films les mieux notes
- Exclue

Ce paramètre est actif seulement si le paramètre "Actif pour les films" est actif.

#### Repertoire des films

Ce paramètre permet d'indiquer dans quel répertoire seront enregistrer les fichiers .strm et .nfo des films récupérés par le service UltraStream. Ce répertoire doit être ajouté manuellement dans votre bibliothèque Kodi, en tant que répertoire de type "Films".

Ce paramètre est actif seulement si le paramètre "Actif pour les films" est actif.

#### Actif pour les series

Ce paramètre permet d'activer le service UltraStream pour les séries. S'il n'est pas activé, aucune récupération de séries ne sera réalisée. Ce paramètre vient en complément du paramètre "Activer le service".

Ce paramètre est actif seulement si le paramètre "Activer le service" est actif.

#### Module des series

Ce paramètre permet de choisir le module utilisé pour récupérer les séries. Le choix disponible sont dépendant de l'annuaire sélectioné dans le paramètre "Source principale" (Onglet Principal). Globalement, les valeurs peuvent être :
- Dernieres series
- Series les plus vus
- Les series de la semaine
- Les series les mieux notes


Ce paramètre est actif seulement si le paramètre "Actif pour les series" est actif

#### Repertoire des series

Ce paramètre permet d'indiquer dans quel répertoire seront enregistrer les fichiers .strm et .nfo des séries récupérées par le service UltraStream. Ce répertoire doit être ajouté manuellement dans votre bibliothèque Kodi, en tant que répertoire de type "Séries".

Ce paramètre est actif seulement si le paramètre "Actif pour les series" est actif.

## Sources de Streaming

Cet onglet affiche la liste des annuaires de streaming. Il est possible d'activé ou de désactivé un annuaire. Si un annuaire est désactivé, alors aucune recherche de liens ou recherche globale ne sera lancée sur cet annuaire.
