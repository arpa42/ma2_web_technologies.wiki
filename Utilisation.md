![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/header.png?raw=true)

Depuis la barre de navigation, visible ci-dessus, il est possible d'atteindre les pages de l'application:
* [La page des produits](#product)
* [L'historique](#Historique)
* [L'administration des utilisateurs](#admin)
* [La page de sélection de l'utilisateur](#selectuser) (une fois un utilisateur sélectionné le lien connexion se transforme en lien de déconnexion).

# <a id="product" />Page des produits (Page Accueil)

Une fois que le domaine où se trouve l'application est accédé, la page visible à la Figure ci-dessous apparaît. Cette page contient une table reprenant tous les produits disponibles ou en cours d'utilisation et peut être consultée sans devoir s'identifier (l'identification est expliquée dans la section [Identification](#Identification)). 

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/product.jpeg?raw=true)

Une fois sur cette page, il est possible de trier ou d'ordonner les produits à l'aide de différents outils. Il est ainsi possible de:
1. Changer le nombre de produits à afficher sur la page.
2. Ordonner selon une colonne en appuyant sur le nom des colonnes. Il est également possible de sélectionner plusieurs colonnes pour un ordonnancement en appuyant sur la touche SHIFT tout en sélectionnant les noms des colonnes. 
3. Faire une recherche sur tous les éléments de la table.
4. Faire une recherche avancée (voir [Recherche avancée](#rechercheA)).

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/recherche.jpeg?raw=true)

Chaque produit de la liste dispose d'un bouton d'information. Si le numéro de CAS du produit est répertorié dans PubChem les informations sur la formule chimique, le poids moléculaire, les sécurités liés au produit et le lien vers la page PubChem du produit sont fournis (voir exemple ci-dessous).

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/info.png?raw=true) 

## <a id="rechercheA" />Recherche avancée

Sur la page reprenant les produits il est possible de dérouler un menu permettant de sélectionner différents filtres.
Tel qu'il est visible dans la Figure ci-dessous, il est alors possible de sélectionner les informations souhaitées. 

Dès qu'un choix est effectué dans un filtre les autres filtres seront automatiquement affectés afin de n'afficher que les éléments correspondant au choix.

Chaque filtre dispose de 4 outils permettant d'affiner sa recherche dans celui-ci:
1. Recherche à l'aide de mot clé.
2. Réinitialisation du filtre.
3. Tri par nom.
4. Tri par nombre d'occurrences.

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/advanced.jpeg?raw=true)

## Ajouter un produit
**_NOTE_** Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalité (l'identification est expliquée dans la section [Identification](#Identification))

Pour ajouter un produit il est nécessaire d'appuyer sur le bouton "Ajouter" qui affiche alors un formulaire à remplir comme on peut le voir dans la figure ci-dessous.
Celui-ci demande:
* Le numéro de CAS.
* Le nom du produit.
* La masse/le volume du produit.
* La concentration du produit.
* Le nombre de produits ayant ces caractéristiques à rajouter.
* L'emplacement du produit.

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/addprod.jpeg?raw=true)

Si un numéro de CAS connu est sélectionné ou complété manuellement le nom correspondant à celui-ci dans la base de données (ou sur PuChem s’il n'existe pas dans la base de donnée) sera automatiquement sélectionné afin de compléter le nom du produit dans le formulaire.
Si une incompatibilité entre le produit chimique devant être créé et un produit se trouvant à l'emplacement sélectionné est détecté le programme le signalera à l'aide d'une popup (visible à la Figure ci-dessous). Celle-ci permettra de valider la création malgré le conflit ou de retourner sur le formulaire afin d'y modifier les informations.

## Ranger/Prendre un produit

> **_NOTE:_** Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalité (l'identification est expliquée dans la section [Identification](#Identification))

Chaque produit affiché sur la page des produits dispose d'un bouton permettant de le ranger (s'il est utilisé) ou de le prendre (s'il est dans le stock).
Pour prendre/ranger un produit, il suffit d'appuyer sur celui-ci.

## Supprimer un/des produit(s)

> **_NOTE:_** Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))

Il est possible de sélectionner un ou plusieurs produits à l'aide des checkbox correspondantes. Si le bouton supprimer est activé, les produits sélectionnés seront alors tous supprimés de la table. 

## Déplacer un/des produits

> **_NOTE:_** Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))

Il est possible de sélectionner un ou plusieurs produits à l'aide des checkbox correspondantes. Un formulaire permettant dde choisir le nouvel emplacement des produits apparaîtra après avoir cliquer sur le bouton déplacer.


![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/moveproduct.png?raw=true)

# <a id="Historique" /> Historique

Un historique des actions réalisées sur les produits est disponible sur la page "Historique". Celle-ci dispose d'un ensemble d'outils facilitant la rechercher d'informations dans l'historique. Il est ainsi possible de :
1. Changer le nombre de produits à afficher sur la page.
2. D'ordonnancer selon une colonne en appuyant sur le nom des colonnes. Il est également possible de sélectionner plusieurs colonnes pour un ordonnancement en appuyant sur la touche SHIFT tout en sélectionnant les noms des colonnes.
3. De faire une recherche dans l'historique selon le filtre sélectionné.
![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/historique.jpeg?raw=true)

L'historique reprend chaque action réalisée avec le produit affecté avec son identifiant, l'utilisateur ayant réalisé l'action et la date à laquelle celle-ci a été effectuée. L'identifiant du produit consultable dans la [table reprenant l'ensemble des produits](#product), correspond à l'identifiant donné à celui-ci par l'application.


# <a id="Identification" />Identification

Il existe deux systèmes d'authentification:
* **La connexion simple:** qui permet de s'authentifier en tant qu'utilisateur et de pouvoir exécuter des actions sur les produits (créer/supprimer/déplacer/prendre/ranger un produit).
* **La connexion administrateur:** qui permet d'accéder à la page de gestion des utilisateurs afin de modifier les informations (et le mot de passe) de ceux-ci ou de créer de nouveaux utilisateurs.

## <a id="selectuser" />Connexion simple

Sur la page de sélection d'un profil (voir Figure ci-dessous), l'ensemble des utilisateurs répertoriés dans la base de données apparaît. Il est alors possible de se connecter avec un utilisateur en sélectionnant un de ceux-ci. Une redirection vers la [page reprenant l'ensemble des produits](#product) sera effectuée une fois connecté. Pour se déconnecter il faut appuyer sur le bouton "Déconnexion".

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/userSelect.jpeg?raw=true)

## Connexion administrateur

Sur la page de connexion administrateur (voir Figure ci-dessous), si le matricule et le mot de passe d'un compte ayant les droits d'administrateur sont rentrés, la page [d'aministration des utilisateurs](#admin) sera affichée. 

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/connexionAdmin.jpeg?raw=true)

Il est aussi possible de se connecter avec les droits de super administrateur afin d'avoir plus de droits au niveau des modifications.
Les paramètres pour la connexion à ce compte sont définis à la création de la base de données:


>"matricule":ULIMS_SUPERUSER 
>
>"mot de passe":UmonsLIMS 

Cependant ceux-ci peuvent être modifiés par la suite depuis la page [d'aministration des utilisateurs](#admin).


# <a id="admin" />Administration des utilisateurs

La page d'administration des utilisateurs visible à la Figure ci-dessous, répertorie tous les utilisateurs enregistrés dans la base de données. Il est possible d'ordonner la table selon une colonne en appuyant sur le nom des colonnes. Il est également possible de sélectionner plusieurs colonnes pour un ordonnancement en appuyant sur la touche SHIFT tout en sélectionnant les noms des colonnes.

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/user.jpeg?raw=true)

## Ajout d'un utilisateur

Il est possible d'ajouter un utilisateur en appuyant sur le bouton ajouter. Le formulaire (ci-dessous) permettant d'ajouter un utilisateur apparaîtra.
Celui-ci se compose des champs suivant:
1. Le nom de l'utilisateur
2. Le prénom de l'utilisateur
3. Le matricule de l'utilisateur
4. Le mot de passe de l'utilisateur. Celui-ci pourra être utilisé par l'utilisateur pour se connecter à la page [d'aministration des utilisateurs](#admin) s'il a le rôle d'administrateur. Le mot de passe peut être modifié par la suite.

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/ajoutUser.jpeg?raw=true)
 

## Modification d'un utilisateur

Les informations d'un utilisateur peuvent être modifiées à l'aide du bouton correspondant dans la page [d'aministration des utilisateurs](#admin). Une fois le bouton cliqué, un formulaire apparaît. Celui-ci se compose des champs suivants:
1. Le nom de l'utilisateur
2. Le prénom de l'utilisateur
3. Le matricule de l'utilisateur
4. Le mot de passe de l'utilisateur. Si ce champ n'est pas rempli le mot de passe ne sera pas modifié.
5. Le rôle de l'utilisateur. Celui-ci ne peut être modifié que par le "Super administrateur".

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/updateUser.jpeg?raw=true)

Les comptes "administrateur" ne peuvent être modifiés que par le "Super administrateur".

## Suppression d'un utilisateur

Après la sélection du/des utilisateurs à supprimer dans la table grâce aux checkbox, les utilisateurs sélectionnés peuvent être supprimés en cliquant sur le bouton de suppression.

![](https://github.com/ArnaudPalgen/ma2_web_technologies/blob/develop/Docs/image/deleteuser.jpeg?raw=true)