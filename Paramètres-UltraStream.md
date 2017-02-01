Cette page décrit les différents paramètres de l'addon UltraStream et leurs impacts.
___

## Onglet Général

#### Source principale :

Ce paramètre est une liste déroulante des différents annuaires de streaming disponible et sélectionnable. 
Les annuaires actuellement disponibles sont :
- DPStream
- DPStreaming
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
-Android Browser
-Firefox
-Chrome
-Opera
-Opera for TV

Il est donc nécessaire que le nvaigateur choisi soit installé via le PlayStore.

Le paramètre "Naviguateur Web a utiliser pour Real-debrid" permet de choisir un autre navigateur lorsque le lien est un lien débridé par Real-Debrid.

#### Recuperation des informations

Ce paramètre permet d'indiquer si l'addon doit récupérer les métadonnées (synopsis, notation, pochette, acteurs etc...) des éléments. Attention la recherche des métadonnées ralentit l'affichage des éléments. 
Pour activer ce paramètre il est nécessaire de choisir la source d'informations sur laquelle récupérer les métadonnées. Les sources disponibles sont :
- TheMovieDb.org
- Metahandler (Module Kodi pour récupérer les métadonnées, il est préférable d'utiliser cette source)

Pour désactiver ce paramètre il faut choisir la valeur *None*.

#### Nombre de thread pour recuperer les informations (Default: 1)

Ce paramètre est disponible seulement si le paramètre "Recuperation des informations" est actif (différent de *None*).
Ce paramètre permet d'indiquer combien de traitement parallèle sont lancés pour récupérer les métadonnées. Par défaut, nous lancons qu'un seul traitement (cela est préconisé). Mettre une valeur supérieur à 1 accélère le traitement. Néanmoins attention, il y a généralement autorisé de récupérer des métadonnées en nombre limité par seconde en fonction de la source choisi dans le paramètre "Recuperation des informations".

#### Type d historique

Ce paramètre permet d'activé l'historisation des vidéos visionnées.
Il y a 2 valeurs possibles :
-Xml => L'historisation est sauvegardé dans un fichier xml. Cette option est la plus simple mais si le fichier est corrompue, la fonctionnalité est désactivé.
-SqlLite => L'historisation est sauvegardé dans une base de donéne SqlLite. Cette option est la plus fiable et préconisée.

Pour désactiver ce paramètre il faut choisir la valeur *None*.

___

## Onglet Paramètre de téléchargement

#### Module de telechargement

#### Repertoire de telechargement

#### MyJD Email

#### MyJD Mot de passe

#### MyJD Device

#### Repertoire temporaire

## Onglet Recherche

### Recherche

#### Utiliser la recherche globale

#### Afficher seulement la recherche globale

### Watamovie

#### Activer la recherche Watamovie

#### Utiliser le skin Estuary

## UltraStream Services

#### Activer le service

#### Actif pour les films

#### Module des films

#### Repertoire des films

#### Actif pour les series

#### Module des series

#### Repertoire des series

## Sources de Streaming