# <a id="product" />Page des produits (Page Accueil)

Une fois que le domaine où se trouve l'application est accédé, la page visible à la Figure ci-dessous apparaît. Cette page contient une table reprenant tous les produits disponibles ou en cours d'utilisation et peut être consultée sans devoir s'identifier (l'identification est expliquée dans la section [Identification](#Identification)). 

%produit

Une fois sur cette page il est possible de trier ou d'ordonner les produits à l'aide de différents outils. Il est ainsi possible de:
1. Changer le nombre de produit afficher sur la page.
2. Ordonner selon une colonne en appuyant sur le nom des colonnes. Il est possble de sélectionner plusieurs colonnes pour un ordonnancement en appuyant sur la touche SHIFT tout en sélectionnant les nom des colonnes. 
3. Faire une recherche sur tout les éléments de la table.
4. Faire une recherche avancée (voir [Recherche avancée](#rechercheA)).

%produitrecherche

Chaque produit de la liste dispose d'un bouton d'information. Si le numéro de cas du produit est répertorié dans PubChem les informations sur la formule chimique, le poids moléculaire, les sécurités liés au produit et le lien vers la page PubChem du produit sont fournis (voir exemple ci-dessous). 

## <a id="rechercheA" />Recherche avancée

Sur la page reprenant les produits il est possible de dérouler un menu permettant de sélectionner différent filtres.
Tel qu'il est visible dans la Figure ci-dessous, il est alors possible de sélectionner les informations souhaitée. 

Dés qu'un choix est effectué dans un filtre les autres filtres seront automatiquement affecté afin de n'afficher que les éléments correspodant au choix.

Chaque filtre dispose de 4 outils permettant d'affiner sa recherche dans celui-ci:
1. Recherche à l'aide de mot clé.
2. Réinitialisation du filtre.
3. Tri par nom.
4. Tri par nombre d'occurences.

## Ajouter un produit
---
**NOTE**
Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))
---

Pour ajouter un produit il est nécessaire d'appuyer sur le bouton "Ajouter" qui affiche alors un formulaire à remplir comme on peut le voir dans la figure ci-dessous.
Celui-ci demande:
* Le numéro de CAS.
* Le nom du produit.
* La masse/le volume du produit.
* La concentration du produit.
* Le nombre de produit ayant ces caractéristiques à rajouter.
* L'emplacement du produit.

Si un numéro de CAS connu est sélectionné ou complété manuellement le nom correspondant à celui-ci dans la base de donnée (ou sur PuChem si il n'existe pas dans la base de donnée) sera automatiquement sélectionné afin de compléter le nom du produit dans le formulaire.
Si une incompatibilité entre le produit chimique devant être créé et un produit se trouvant à l'emplacement sélectionné est détecté le programme le signalera à l'aide d'une popup (visible à la Figure ci-dessous). Celle-ci permettra de valider la création malgré le conflit ou de retourner sur le formulaire afin d'y modifier les informations.

## Ranger/Prendre un produit

---
**NOTE**
Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))
---

Chaque produit affiché sur la page des produits dispose d'un bouton permettant de le ranger (s'il est utilisé) ou de le prendre (s'il est libre).
Pour prendre/ranger un produit il suffit simplement d'appuyer sur celui-ci.

## Supprimer un/des produit(s)

---
**NOTE**
Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))
---

Il est possible de sélectionner un ou plusieurs produits à l'aide des checkbox correspondant. Si le boutton supprimer est activer, les produits sélectionnés seront alors tous supprimés de la table. 

## Déplacer un/des produits

---
**NOTE**
Il est nécessaire d'être identifié afin d'accéder à cette fonctionnalitée (l'identification est expliquée dans la section [Identification](#Identification))
---

Il est possible de sélectionner un ou plusieurs produits à l'aide des checkbox correspondant.%%%TO DO

# Historique

Un historique des actions réalisées sur les produits est disponible sur la page ``Historique". Celle-ci dispose d'un ensemble d'outil facilitant la rechercher d'infromations dans l'historique. Il est ainsi possible de :
1. Changer le nombre de produit afficher sur la page.
2. D'ordonnancer selon une colonne en appuyant sur le nom des colonnes. Il est possble de sélectionner plusieurs colonnes pour un ordonnancement en appuyant sur la touche SHIFT tout en sélectionnant les nom des colonnes.
3. De faire une recherche dans l'historique selon le filtre sélectionné.

L'historique reprend chaque action réalisée avec le produit affecté avec son identifiant, l'utilisateur ayant réalisé l'action et la date à l'aquelle celle-ci a été effectuée. L'identifiant du produit consultable dans la [table reprenant l'ensemble des produits](#product), correspond à l'identifiant donné à celui-ci par l'application.


# <a id="Identification" />Identification

Il existe deux système d'autentification:
* La connexion simple qui permet de s'autentifieren tant qu'utilisateur et de pouvoir exécuter des actions sur les produits (créer/supprimer/déplacer/prendre/ranger un produit).
* La connexion administrateur qui permet d'accéder à la page de gestion des utilisateurs afin de modifier les informations (et le mot de passe) de ceux-ci ou de crééer de nouveaux utilisateurs.

## Connexion simple

Sur la page de sélection d'un profil (voir Figure ci-dessous), l'ensemble des utilisateurs répertoriés dans la base de donnée apparaît. Il est alors possible de se connecter avec un utilisateur en sélectionnant un de ceux-ci. Une redirection vers la [page reprenant l'ensemble des produits](#product) sera effectué une fois connecté. Pour se déconnecter il faut appuyer sur le bouton ``Déconnexion".

## Connexion administrateur

Sur la page de connexion administrateur (voir Figure ci-dessous), si le matricule et le mot de passe d'un compte ayant les droit d'administrateur sont rentrés, la page [d'aministration des utilisateur](#admin) sera affichée. 
Il est aussi possible de se connecter avec les droits de super administrateur afin d'avoir plus de droit au niveau des modifications.
Les paramètres pour la connexion à ce compte sont définis à la création de la base de donnée:
---
``matricule":ULIMS_SUPERUSER 

``mot de passe":UmonsLIMS 
---

Cependant Ceux-ci peuvent être modifiés par la suite depuis la page [d'aministration des utilisateur](#admin).


# <a id="admin" />Administration



## Ajout d'un utilisateur

## Modification d'un utilisateur

## Suppression d'un utilisateur
