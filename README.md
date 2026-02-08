# Documentation Technique API Pizza Fast

*Documentation réalisée par:*

- Mike Pirer  
- Ethan Rano  
- Matthieu ROSINA-VELNOM

## Table des matières 

- [Présentation de l’API](#présentation-de-lapi)  
- [Arborescence des fichiers](#arborescence-des-fichiers)  
- [Base de données](#base-de-données)  
- [Routes](#routes)  
- [Modèles](#modèles)  
- [Librairie](#librairie)  
- [Règle de nommage](#règle-de-nommage)  
- [Config](#config)  
- [Authentification](#authentification)  
- [Gestion des erreurs](#gestion-des-erreurs)

## Présentation de l’API

L’API Pizza Fast est une API REST dédiée à la gestion des livraisons et des commandes de pizzas.  
Elle est développée à 100 % en TypeScript.

## Arborescence des fichiers

### Racine

- **package.json**, **package-lock.json** et **tsconfig.json** : Ces 3 fichiers permettent de configurer les extensions nécessaires pour le projet, comme express ou nodemon.  
- **api.ts** : C’est dans ce fichier que sont définis le port d’écoute et les routes du site (par exemple `/commandes`, `/utilisateurs`, etc.)  
- Le fichier **app.ts** importe l’API et définit le port.  
- Le fichier **serveur.ts** importe le fichier app et c’est lui qui est démarré par la commande `npm run dev`. La liste `config` pourra servir si on a besoin de changer de SGBD et qu’on n’est plus sous MySQL2.   
- **README.md** : Ce fichier sera remplacé par la présente documentation technique.

Le fichier **apiRouter.ts** peut être ignoré.

### Dossier config

- **dbConfig.ts** : Ce fichier établit la configuration de MySQL avec WAMP, pour accéder à la base de données. Tous les modèles y font référence.

### Dossier models

- Tous les fichiers dans ce dossier sont des modèles et accèdent à la base de données par le fichier dbConfig. Le code de ces fichiers est expliqué en détail dans la partie [Modèles](#modèles).

### Dossier routes

- **route.ts** : Ce fichier comporte une classe abstraite `route` qui implémente une fonction `checkIsNumber`. D’autres fonctions peuvent être ajoutées si besoin. Plus de détails sur cette fonction dans la partie [Gestion des erreurs](#gestion-des-erreurs).  
  Toutes les autres classes définies dans ce dossier héritent de cette classe abstraite.  
- **authRoute.ts** : Cette route gère l’authentification. Voir la section [Authentification](#authentification) pour plus de détails.  
- Les fichiers **utilisateursRoute.ts**, **commandeRoute.ts**, **matierePremiereRoute.ts**, **clientRoute.ts** et **recetteRoute.ts** définissent toutes les routes, sous-routes et fonctions nécessaires au programme. Voir le détail dans la partie [Routes](#routes).

Les fichiers **caissierRoute.ts**, **cuisinierRoute.ts** et **imageRoutes.ts** peuvent être ignorés.

### Dossier services

- **authService.ts** : Ce fichier contient toutes les fonctions pour l’authentification utilisant les tokens JWT. La section [Authentification](#authentification) en parle plus en détail.  
- **verifService.ts** : La classe verifService a une fonction `toBoolean`. D’autres fonctions peuvent être ajoutées si besoin. Plus de détails sur cette fonction dans la partie [Gestion des erreurs](#gestion-des-erreurs).

### Dossier types

- Le fichier **types.ts** contient des interfaces. Ce sont un peu comme des classes qui n’ont que des attributs. Il comporte les interfaces `address`, `user`, `client`, `RegisterUserDTO` et `RegisterClientDTO`. Elles facilitent la lisibilité des fonctions dans les modèles et dans authRoute.

### Dossier assets

#### Dossier images

- Ce dossier doit comporter les images nécessaires au programme. Il contient les images utilisées pour les recettes.

C’est le seul dossier que contient le dossier assets, mais si le programme avait besoin d’autres actifs (comme des sons), ils seraient ici.

### Dossier tests

- Le fichier **test.ts** est juste un fichier qui sert à tester les fonctions. Il ne fait pas fonctionner l'application.

### Dossier data

- Le fichier **structure.sql** sert à insérer les tables dans la base de données. Le fichier **donnees.sql** initialise les données de test, pour qu’elles puissent être utilisées par les modèles.

### Dossier docs

- Ce dossier contient toute la documentation qui concerne le projet : le PDF du sujet, le dictionnaire de données (fichier Excel), et le MCD (fichier Looping).

## Base de données

Pour la base de données, nous réutilisons **MySQL**, le système de gestion de base installé automatiquement avec **WampServer (WAMP64)**. 

``` TypeScript  
  host: 'localhost',  
  user: 'root',  
  password: '',   
  database: 'pizzafast'   
``` 

### Présentation des tables

#### Table Matiere_premiere

```SQL  
CREATE TABLE Matiere_premiere(  
   idMP INT AUTO_INCREMENT,  
   nomMP VARCHAR(50),  
   prixMP DECIMAL(10,2),  
   stockMP DECIMAL(8,3),  
   unite VARCHAR(10),  
   PRIMARY KEY(idMP)  
);  
```  
Chaque ligne contient : identifiant, nom, prix (à l’unité ou au kg), stock (en unités ou en kg), unité (qui contiendra soit “unité” soit “kg” en fonction. Peut aussi être mis à “L” au besoin).  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO Matiere_premiere (idMP, nomMP, prixMP, stockMP, unite) VALUES  
(1, 'Pâte à pizza',       2.50, 100, 'unité'),  
(2, 'Sauce tomate',       3.60, 40, 'kg'),  
(3, 'Mozzarella',         7.92, 7.5, 'kg'),  
…  
```

#### Table Utilisateur

```SQL  
CREATE TABLE Utilisateur(  
   idUser INT AUTO_INCREMENT,  
   prenom VARCHAR(50),  
   nom VARCHAR(50),  
   password VARCHAR(255),  
   email VARCHAR(50),  
   PRIMARY KEY(idUser)  
);  
```  
Chaque ligne contient : identifiant, prénom, nom de famille, mot de passe (hashé à chaque insertion de nouvel utilisateur), email.  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO Utilisateur (idUser, prenom, nom, password, email) VALUES  
(NULL, 'Alexandre', 'Boss', 'admin123', 'admin@pizzafast.com'),  
(NULL, 'Mario', 'Rossi', 'cook123', 'mario.rossi@pizzafast.com'),  
(NULL, 'Luigi', 'Verde', 'cook456', 'luigi.verde@pizzafast.com'),  
…  
```  
La valeur idUser est NULL parce qu’à chaque insertion, la clause AUTO_INCREMENT va ajouter 1 à chaque fois.  
Les mots de passe ne sont pas hashés ici parce que ce sont des données de test (non associées à de vrais comptes).

Les 4 tables suivantes ont hérité de la table Utilisateur :

#### Table Admin

```SQL  
CREATE TABLE ADMIN(  
   idUser INT,  
   PRIMARY KEY(idUser),  
   FOREIGN KEY(idUser) REFERENCES Utilisateur(idUser)  
);  
```  
Cette table ne contient que les identifiants des utilisateurs qui sont Admin.  
Un seul compte admin est ajouté dans les données test :  
```SQL  
INSERT INTO ADMIN (idUser) VALUES (1);  
```

#### Table Cuisinier

```SQL  
CREATE TABLE Cuisinier(  
   idUser INT,  
   PRIMARY KEY(idUser),  
   FOREIGN KEY(idUser) REFERENCES Utilisateur(idUser)  
);  
```  
Cette table ne contient que les identifiants des utilisateurs qui sont Cuisiniers.  
Deux comptes cuisiniers sont ajoutés dans les données test :  
```SQL  
INSERT INTO CUISINIER (idUser) VALUES (2), (3);  
```

#### Table Caissier

```SQL  
CREATE TABLE CAISSIER(  
   idUser INT,  
   PRIMARY KEY(idUser),  
   FOREIGN KEY(idUser) REFERENCES Utilisateur(idUser)  
);  
```  
Cette table ne contient que les identifiants des utilisateurs qui sont Caissiers.  
Deux comptes caissiers sont ajoutés dans les données test :  
```SQL  
INSERT INTO CAISSIER (idUser) VALUES (4), (5);  
```

#### Table Client

```SQL  
CREATE TABLE Client(  
   idUser INT,  
   numeroRue INT,  
   nomRue VARCHAR(50),  
   codePostal INT,  
   ville VARCHAR(50),  
   pays VARCHAR(50),  
   PRIMARY KEY(idUser),  
   FOREIGN KEY(idUser) REFERENCES Utilisateur(idUser)  
);  
```  
Chaque ligne contient : identifiant (en référence à Utilisateur), numéro de la rue, nom de la rue, code postal, ville, pays (pour former une adresse).  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO CLIENT (idUser, numeroRue, nomRue, codePostal, ville, pays) VALUES  
(6, 12, 'Rue de Rivoli', 75001, 'Paris', 'France'),  
(7, 45, 'Rue de la République', 69001, 'Lyon', 'France'),  
(8, 78, 'La Canebière', 13001, 'Marseille', 'France'),  
…  
```

#### Table Recette

```SQL  
CREATE TABLE Recette(  
   idRecette INT AUTO_INCREMENT,  
   nomRecette VARCHAR(50),  
   description VARCHAR(150),  
   image VARCHAR(50),  
   estDisponible BOOLEAN,  
   prix DECIMAL(10,2),  
   PRIMARY KEY(idRecette)  
);  
```  
Cette table stocke toutes les recettes de pizzas qui sont au menu.  
Chaque ligne contient : identifiant, nom, description (composants), image (lien vers une image), un booléen qui indique si la recette est disponible, prix de vente.  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO Recette (idRecette, nomRecette, description, image, estDisponible, prix) VALUES  
(1, 'Margherita', 'Sauce tomate, mozzarella, basilic', 'hawaiana.jpg', 1, '9.90'),  
(2, 'Regina', 'Sauce tomate, mozzarella, jambon, champignons', 'Margherita.jpg', 1, '11.90'),  
(3, 'Quatre Fromages', 'Sauce tomate, mozzarella, parmesan, gorgonzola, chèvre', '', 1, '12.90'),  
```  
Tous les liens vers les images n’ont pas été créés, cette partie était encore en phase de test.

#### Table Etat_Commande

```SQL  
CREATE TABLE Etat_commande(  
   idStatus INT,  
   status VARCHAR(50),  
   PRIMARY KEY(idStatus)  
);  
```  
Cette table contient l’identifiant de l’état et un état. Voici à quoi correspond chaque numéro :  
```SQL  
INSERT INTO Etat_commande (idStatus, status) VALUES  
(1, 'En préparation'),  
(2, 'Prête'),  
(3, 'Livrée'),  
(4, 'Annulée');  
```

#### Table Commande

```SQL  
CREATE TABLE Commande(  
   numCommande INT AUTO_INCREMENT,  
   estPayee BOOLEAN,  
   surPlace BOOLEAN,  
   idStatus INT NOT NULL,  
   idUserCaissier INT,  
   idUserClient INT,  
   dateCommande TIMESTAMP DEFAULT CURRENT_TIMESTAMP,  
   PRIMARY KEY(numCommande),  
   FOREIGN KEY(idStatus) REFERENCES Etat_commande(idStatus),  
   FOREIGN KEY(idUserCaissier) REFERENCES CAISSIER(idUser),  
   FOREIGN KEY(idUserClient) REFERENCES CLIENT(idUser)  
);  
```  
Chaque ligne contient : numéro de commande, un booléen qui indique si la commande est payée, un booléen qui indique si elle est à prendre sur place, état de la commande, identifiant du caissier en charge (pas encore initié lors de la création d’une commande), identifiant du client, date de la commande.  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO Commande (numCommande, estPayee, surPlace, idStatus, idUserCaissier, idUserClient, dateCommande) VALUES  
(1, true, true, 3, 4, 6, '2025-12-29 12:30:00'),  
(2, true, false, 3, 4, 7, '2025-12-29 13:45:00'),  
(3, true, true, 2, 5, 8, '2025-12-29 14:15:00'),  
```  
Là encore, ce sont des données de test, donc c’est fait exprès si certaines commandes sont toujours en préparation…

#### Table Necessiter

```SQL  
CREATE TABLE Necessiter(  
   idRecette INT,  
   idMP INT,  
   quantite DECIMAL(5,3),  
   PRIMARY KEY(idMP, idRecette),  
   FOREIGN KEY(idMP) REFERENCES Matiere_premiere(idMP),  
   FOREIGN KEY(idRecette) REFERENCES Recette(idRecette)  
);  
```  
Cette table stocke les matières premières nécessaires à la production de chaque recette.  
Chaque ligne contient : identifiant de la recette, identifiant de la matière première, quantité (de la même unité que dans la table Matiere_premiere).  
Voici les quelques premières lignes (rangées par pizza) :  
```SQL  
-- Margherita  
INSERT INTO Necessiter (idRecette, idMP, quantite) VALUES  
(1, 1, 1), (1, 2, 0.1), (1, 3, 0.075), (1, 10, 0.01);

-- Regina  
INSERT INTO Necessiter (idRecette, idMP, quantite) VALUES  
(2, 1, 1), (2, 2, 0.1), (2, 3, 0.075), (2, 4, 0.2), (2, 5, 0.2);  
…  
```  
Cette table est utile pour mettre à jour le stock à chaque nouvelle commande.

#### Table Contenir

```SQL  
CREATE TABLE Contenir(  
   idRecette INT,  
   numCommande INT,  
   quantite INT,  
   PRIMARY KEY(idRecette, numCommande),  
   FOREIGN KEY(idRecette) REFERENCES Recette(idRecette),  
   FOREIGN KEY(numCommande) REFERENCES Commande(numCommande)  
);  
```  
Cette table stocke les recettes que contiennent les commandes.  
Chaque ligne contient : identifiant de la recette, numéro de commande, quantité.  
Voici les quelques premières lignes :  
```SQL  
INSERT INTO Contenir (idRecette, numCommande, quantite) VALUES  
(1, 1, 2),  
(2, 1, 1),  
(4, 2, 2),  
(5, 3, 1),  
(3, 3, 1),  
…  
```  
**La table Preparation n’a pas d’utilité. Si besoin, on peut ajouter une colonne à la table Commande pour indiquer le cuisinier assigné à chaque commande.**

## Routes

### Présentation des Routes

 L’API contient de nombreuses routes :  
```TypeScript  
        this.app.use('/utilisateurs', routerUser);  
        this.app.use('/commandes', routerCmd);  
        this.app.use('/matieresPremieres', routerMP);  
        this.app.use('/clients',routerClient);  
        this.app.use('/recettes',routerRecette);  
        this.app.use('/auth',routerAuth);  
```

#### Route utilisateur

Cette route contient différents endpoints :   
``` TypeScript  
        this.router.get("/names", this.getAllNames);  
        this.router.get("/:id/name", this.getNameById);  
        this.router.get("/:id/password", this.getPasswordById);  
        this.router.get("/:id/email", this.getEmailById);  
        this.router.get("/byEmail/:email", this.getIdByEmail);

        this.router.put("/:id/changeFirstName/:newFirstName", this.updateFirstName);  
        this.router.put("/:id/changeLastName/:newLastName",this.updateLastName);  
        this.router.put("/:id/changePassword/:newPassword",this.updatePassword);  
        this.router.put("/:id/changeEmail/:newEmail",this.updateEmail);  
        this.router.put("/:id/assignRole", this.assignRoleToUser);

        this.router.delete("/:id/delete",this.deleteUser);  
``` 

##### Requête GET

`utilisateurs/names/` : donne le nom de famille ainsi que le prénom de tous les utilisateurs dans la base de données.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.   
**Réponse :**   
``` JSON  
[  
    {  
        "nom": "Boss",  
        "prenom": "Alexandre"  
    },  
    {  
        "nom": "Rossi",  
        "prenom": "Mario"  
    },  
    {  
        "nom": "RosinaAdmin",  
        "prenom": "MatthieuAdmin"  
    }  
…  
]  
```  
`utilisateurs/:id/name` : donne le nom de famille ainsi que le prénom d’un utilisateur spécifique, identifié par son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)

``` JSON  
{  
    "nom": "Rossi",  
    "prenom": "Mario"  
}  
```  
`utilisateurs/:id/password` : donne le hash du mot de passe d’un utilisateur en fonction de son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.   
**Réponse :** (exemple)  
```JSON  
"$2b$10$9DVBileZPSpECVjcLUk2aOMp5iLNAAKGSe40FgLRNRnO4BHN.SS4y"  
``` 

`utilisateurs/:id/email` : donne l’email d’un utilisateur en fonction de son :id.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "email": "admin@pizzafast.com"  
    }  
]  
```  
`utilisateurs/byEmail/:email` : donne l’**id** d’un utilisateur en fonction de son `:email`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON

1  
```

##### Requête PUT

`utilisateurs/:id/changeFirstName/:newFirstName`   Permet de changer le prénom d’un utilisateur par celui passé en paramètre (`:newFirstName`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```  
`utilisateurs/:id/changeLastName/:newLastName` : Permet de changer le nom de famille d’un utilisateur par celui passé en paramètre (`:newLastName`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.

**Réponse :**  
```JSON  
"success": "Update successful"  
```  
`utilisateurs/:id/changePassword/:newPassword` : Permet de changer le mot de passe d’un utilisateur par celui passé en paramètre (`:newPassword`) en fonction de son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :** (exemple)  
```JSON  
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MTEsInJvbGUiOiJhZG1pbiIsImlhdCI6MTc3MDEyMTMyMSwiZXhwIjoxNzcwMTg2MTIxfQ.sfKFiCY6WSSJGyeqfUxo7XwLPM1rLBSdqJmmrDBjmcY  
```  
`utilisateurs/:id/changeEmail/:newEmail` : Permet de changer l’email d’un utilisateur par celui passé en paramètre (`:newEmail`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
```JSON  
{  
    "success": "Update successful"  
}  
```  
`utilisateurs/:id/assignRole/` :Permet l’attribution d’un rôle à un utilisateur transmis dans le corps de la requête en fonction de l’`id`.  
**Précision:**  L’accès à cette ressource est réservé aux utilisateurs possédant un token d’administration.L’administrateur peut assigner les rôles : « client », « admin », « cuisinier » ou « caissier ». Si le rôle choisi est client, un objet `addressData` est attendu.  
**Body (exemple) :**  
```JSON5  
{  
// Role={"client"||"admin"|| "cuisinier"|| "caissier”}  
  "newRole": "role",  
//addressData champ obligatoire si le rôle choisi est client.

  "addressData": {  
    "numeroRue": 123,  
    "nomRue": "rue des Lilas",  
    "codePostal": 75001,  
    "ville": "Paris",  
    "pays": "France"  
  }  
}  
```  
**Réponse :**  
```JSON  
{  
    "success": "Role assigned successfully"  
}  
```

##### Requête DELETE

`utilisateurs/:id/delete` :Permet de supprimer un utilisateur en fonction de sont `:id`.  
**Précision :** L’accès à cette ressource est réservé aux utilisateurs possédant un token d’administration.  
**Réponse :**  
```JSON  
{  
    "success": "Deletion successful"  
}  
```

#### Route Clients 

Cette route contient différents endpoints :   
``` TypeScript  
        this.router.get('/:id/ville', this.getVille);  
        this.router.get('/:id/codePostal',this.getCodePostal);  
        this.router.get('/:id/nomRue',this.getNomRue);  
        this.router.get('/:id/numeroRue',this.getNumeroRue);  
        this.router.get('/:id/pays',this.getPays);  
        this.router.get('/:id/historique',this.getHistoriqueCommandes);  
        this.router.put('/:id/changeVille/:newVille', this.updateVille);  
        this.router.put('/:id/changeCodePostal/:newCodePostal',this.updateCodePostal);  
        this.router.put('/:id/changeNomRue/:newNomRue',this.updateNomRue);  
        this.router.put("/:id/changeNumeroRue/:newNumeroRue",this.updateNumeroRue);  
        this.router.put("/:id/changePays/:newPays",this.updatePays);  
        this.router.post('/:id/newCommande',this.newCommande);  
``` 

##### Requête GET

`clients/:id/ville` : donne la ville d’un client identifié par son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "ville": "Le Robert"  
    }  
]  
```  
`clients/:id/codePostal` : donne le code postal d’un client identifié par son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "codePostal": 97231  
    }  
]  
```  
`clients/:id/nomRue` : donne le nom de la rue d’un client identifié par son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "nomRue": "Allée Les Flamboyants"  
    }  
]  
```  
`clients/:id/numeroRue` : donne le numéro de la rue d’un client identifié par son `:id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "numeroRue": 7  
    }  
]  
```  
`clients/:id/pays` : donne le pays d’un client identifié par son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "pays": "Martinique"  
    }  
]  
```  
`clients/:id/historique` : donne l’historique des commandes d’un client (avec numéro, date et détails de la commande), identifié par son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée ont accès à cette ressource.  
**Réponse :** (exemple)  
```JSON  
[  
    {  
        "numCommande": 9,  
        "dateCommande": "2026-01-29T13:00:41.000Z",  
        "details": [  
            {  
                "nomRecette": "Quatre Fromages",  
                "description": "Sauce tomate, mozzarella, parmesan, gorgonzola, chèvre",  
                "quantite": 2  
            },  
            {  
                "nomRecette": "Calzone",  
                "description": "Pizza fermée avec jambon, mozzarella, champignons",  
                "quantite": 1  
            }  
        ]  
    }  
]  
```

##### Requête PUT

`clients/:id/changeVille/:newVille` : Permet de changer la ville d’un utilisateur par celle passée en paramètre (`:newVille`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```  
`clients/:id/changeCodePostal/:newCodePostal` : Permet de changer le code postal d’un utilisateur par celui passé en paramètre (`:newCodePostal`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```  
`clients/:id/changeNomRue/:newNomRue` : Permet de changer le nom de la rue d’un utilisateur par celui passé en paramètre (`:newNomRue`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```  
`clients/:id/changeNumeroRue/:newNumeroRue` : Permet de changer le numéro de la rue d’un utilisateur par celui passé en paramètre (`:newNumeroRue`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```  
`clients/:id/changePays/:newPays` : Permet de changer le pays d’un utilisateur par celui passé en paramètre (`:newPays`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou l’utilisateur concerné par cette donnée peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
"success": "Update successful"  
```

##### Requête POST

`clients/:id/newCommande/` : Permet la création d’une nouvelle commande pour un client, dont le contenu est transmis dans le corps de la requête, en fonction de l’`id`.  
**Précision :** L’accès à cette ressource est réservé aux utilisateurs possédant un token d’administration et au client ayant cet `id`.  
**Body :**  
```JSON  
{  
    "contenu": [  
        {  
            "idRecette": 6,  
            "quantite": 2  
        }, {  
            "idRecette": 1,  
            "quantite": 1  
        }  
    ]  
}  
```  
**Réponse :**  
```JSON  
{  
    "success": "Order created successfully",  
    "newNumCommande": 10  
}  
```

#### Route Recette

##### Requête GET

`recettes/:id/nom` : Permet d’obtenir le nom d’une recette à partir de son :`id`.  
**Réponse :**  
``` JSON  
[  
    {  
        "nomRecette": "Margherita"  
    }  
]  
```  
`recettes/:id/description` : Permet d’obtenir la description d’une recette à partir de son :`id`.  
**Réponse :**  
``` JSON  
[  
    {  
        "description": "Sauce tomate, mozzarella, basilic"  
    }  
]  
```  
`recettes/:id/image` : Permet d’obtenir l’image d’une recette à partir de son :`id`.  
**Réponse**:  
```JSON5  
// image = Image de la recette.  
image  
```  
`recettes/:id/disponible` : Permet d’obtenir la disponibilité d’une recette à partir de son :`id`.  
**Réponse :**  
``` JSON  
[  
    {  
        "estDisponible": 1 || 0  
    }  
]  
```  
`recettes/:id/prix` : Permet d’obtenir le prix d'une recette à partir de son :`id`.  
**Réponse :**  
``` JSON  
[  
    {  
        "prix": "9.90"  
    }  
]  
```  
`recettes/:id/matieresPremieres` : Permet d’obtenir l’id des matières premières d’une recette à partir de son :`id`.  
**Réponse :**  
``` JSON  
[  
    {  
        "idMP": 1  
    },  
    {  
        "idMP": 2  
    },  
    {  
        "idMP": 3  
    },  
    {  
        "idMP": 10  
    }  
]  
```  
`recettes/:id/checkExists` : Permet de vérifier si une recette existe à partir de son :`id`.  
**Réponse :**  
``` JSON  
true  
```  
`recettes/:id/coutDeProduction` : Permet d’obtenir le coût de production d’une   
recette à partir de son :`id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource. 

**Réponse :**  
``` JSON  
"3.75"  
```

##### Requête PUT

`recettes/:id/changeNom/:newName` : Permet de changer le nom d’une recette par celle passée en paramètre (`:newName`) en fonction de son `id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.   
**Réponse :**  
``` JSON  
{  
    "success": "Update successful"  
}  
```  
`recettes/:id/changeDescription/:newDescription` : Permet de changer le nom d’une recette par celle passée en paramètre (`:newDescription`) en fonction de son :`id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Update successful"  
}  
```  
`recettes/:id/changeImage/:newImage` : Permet de changer le nom d’une recette par celle passée en paramètre (`:newImage(nom de l’image)`) en fonction de son :`id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Update successful"  
}  
```  
`recettes/:id/changeDisponible/:newDisponible` : Permet de changer le nom d’une recettes par celle passée en paramètre (`:newDisponible(1||0)`) en fonction de son :`id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Update successful"  
}  
```  
`recettes/:id/changePrix/:newPrix`: Permet de changer le nom d’une recettes par celle passée en paramètre (`:newPrix`) en fonction de son :`id`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Update successful"  
}  
```

##### Requête POST

`recettes/create`: Permet d'ajouter une nouvelle recette dans la base de données.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Recipe created successfully",  
    "idRecette": 9  
}  
```

##### Requête DELETE

`recettes/:id/delete` :  Permet de supprimer une recette en fonction de son id.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :**  
``` JSON  
{  
    "success": "Recipe deleted successfully"  
}  
```

#### Route Matières premières

Cette route contient différents endpoints :  
```TypeScript  
this.router.get("/:id/name", this.getNameById);  
this.router.get("/:id/prix", this.getPrixById);  
this.router.get("/:id/unite", this.getUniteById);  
this.router.get("/:id/stock", this.getStockById);

this.router.put("/:id/changeName/:newName", this.updateName);  
this.router.put("/:id/changePrix/:newPrix", this.updatePrix);  
this.router.put("/:id/changeStock/:newStock", this.updateStock);  
this.router.put("/:id/changeUnite/:newUnite", this.updateUnite);  
```

#### Requête GET 

`matierepremiere/` : Donne la liste complète de toutes les matières premières présentes dans la base de données.  
**Précision** : L’accès à cette ressource est réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse (exemple)** :  
```JSON  
[  
  {  
    "id": 1,  
    "nom": "Mozzarella",  
    "prix": 6.5,  
    "unite": "kg",  
    "stock": 12  
  },  
  {  
    "id": 2,  
    "nom": "Sauce tomate",  
    "prix": 2.3,  
    "unite": "litre",  
    "stock": 20  
  }  
]  
```  
`matierepremiere/:id/name` : Donne le nom d’une matière première identifiée par son `:id`.  
**Précision** : Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse (exemple)** :  
```JSON  
{  
  "nom": "Mozzarella"  
}  
```

`matierepremiere/:id/prix` : Donne le prix unitaire d’une matière première en fonction de son `:id`.  
**Précision** : Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse (exemple)** :  
```  
6.5  
```  
`matierepremiere/:id/unite` : Donne l’unité de mesure d’une matière première (gramme, kilogramme, litre ou unité).  
**Précision** :  
 Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse (exemple)** :  
```  
"kg"  
```  
`matierepremiere/:id/stock` : Donne la quantité en stock d’une matière première en fonction de son `:id`.  
**Précision** : Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse (exemple)** :  
```  
12  
```

#### Requête PUT 

`matierepremiere/:id/changeName/:newName` : Permet de modifier le nom d’une matière première par celui passé en paramètre (`:newName`) en fonction de son `:id`.  
**Précision** : L’accès à cette ressource est réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse** :  
```JSON  
{  
  "success": "Update successful"  
}  
```  
`matierepremiere/:id/changePrix/:newPrix` : Permet de modifier le prix unitaire d’une matière première.  
**Précision** : Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse** :  
```JSON  
{  
  "success": "Update successful"  
}  
```  
`matierepremiere/:id/changeStock/:newStock` : Permet de modifier la quantité en stock d’une matière première.  
**Précision** : Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse** :  
```JSON  
{  
  "success": "Update successful"  
}  
```  
`matierepremiere/:id/changeUnite/:newUnite` : Permet de modifier l’unité de mesure d’une matière première.  
**Précision** : Accès réservé aux utilisateurs disposant d’un token administrateur.  
**Réponse** :  
```JSON  
{  
  "success": "Update successful"  
}  
```

#### Route Commandes

Voici les endpoints de cette route :  
```TypeScript  
        this.router.get('/:num/recettes', this.getNomsRecettesByNum);  
        this.router.get('/:num/client', this.getIdUserClientByNum);  
        this.router.get('/:num/caissier', this.getIdUserCaissierByNum);  
        this.router.get('/:num/date', this.getDateByNum);  
        this.router.get('/:num/estPayee', this.getEstPayeeByNum);  
        this.router.get('/:num/status', this.getStatusOfCommande);  
        this.router.get('/:num/type', this.getTypeCommande);  
        this.router.get('/enPreparation', this.getAllCommandesEnPreparation);  
        this.router.put('/:num/changeCaissier/:newIdUserCaissier', this.updateCaissier);  
        this.router.put('/:num/changeEstPayee/:estPayee', this.updateEstPayee);  
        this.router.put('/:num/changeStatus/:newStatus', this.updateStatus);  
        this.router.delete('/:num/delete', this.deleteCommande);  
```

##### Requête GET

`commandes/:num/recettes` : Permet d’obtenir le nom des recettes à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou le client propriétaire de la commande ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
[  
    {  
        "nomRecette": "Quatre Fromages",  
        "description": "Sauce tomate, mozzarella, parmesan, gorgonzola, chèvre",  
        "quantite": 2  
    },  
    {  
        "nomRecette": "Calzone",  
        "description": "Pizza fermée avec jambon, mozzarella, champignons",  
        "quantite": 1  
    }  
]  
```  
`commandes/:num/client` : Permet d’obtenir l’identifiant du client propriétaire de la commande à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "idUserClient": 12  
}  
```  
`commandes/:num/caissier` : Permet d’obtenir l’identifiant du caissier en charge de la commande à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "idUserCaissier": 4  
}  
```  
`commandes/:num/date` : Permet d’obtenir la date de la commande à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou le client propriétaire de la commande ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "dateCommande": "2026-01-29T13:00:41.000Z"  
}  
```  
`commandes/:num/estPayee` : Permet de savoir si la commande est payée à partir de son `:num`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou caissier ou le client propriétaire de la commande ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "estPayee": 0  
}  
```  
`commandes/:num/status` : Permet d’obtenir l’état de la commande à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou caissier ou le client propriétaire de la commande ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "status": "Prête"  
}  
```  
`commandes/:num/type` : Permet d’obtenir le type de la commande (sur place ou à emporter) à partir du `:num` de commande.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou caissier ou le client propriétaire de la commande ont accès à cette ressource.  
**Réponse :** (exemple)  
``` JSON  
{  
    "type": "Sur place"  
}  
```  
`commandes/enPreparation/` : donne le détail de toutes les commandes dont l’état est “En préparation”.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou cuisinier ont accès à cette ressource.   
**Réponse :**   
``` JSON  
{  
    "commandes": [  
        {  
            "num": 4,  
            "nomRecette": "Regina",  
            "description": "Sauce tomate, mozzarella, jambon, champignons",  
            "quantite": 3  
        },  
        {  
            "num": 6,  
            "nomRecette": "Chorizo",  
            "description": "Sauce tomate, mozzarella, chorizo, poivrons",  
            "quantite": 2  
        },  
        {  
            "num": 7,  
            "nomRecette": "Calzone",  
            "description": "Pizza fermée avec jambon, mozzarella, champignons",  
            "quantite": 1  
        },  
        {  
            "num": 7,  
            "nomRecette": "Napolitaine",  
            "description": "Sauce tomate, mozzarella, anchois, olives, câpres",  
            "quantite": 1  
        },  
…  
    ]  
}  
```

##### Requête PUT

`commandes/:num/changeCaissier/:newIdUserCaissier`  Permet de changer le caissier d’une commande par celui passé en paramètre (`:newIdUserCaissier`) en fonction de son `num`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
    "updated": true  
```  
`commandes/:num/changeEstPayee/:estPayee`  Permet d’entrer si une commande a été payée ou non avec le booléen passé en paramètre (`:estPayee`) en fonction de son `num`.  
**Précision :** Seuls les utilisateurs disposant d’un token administrateur ou caissier peuvent effectuer ce changement.  
**Réponse :**  
``` JSON  
    "updated": true  
```  
`commandes/:num/changeStatus/:newStatus`  Permet de changer l’état d’une commande par celui passé en paramètre (`:newStatus`) en fonction de son `num`.  
(Voir les données de la table Etat_commande.)  
**Précision :** Un admin peut changer à n’importe quel état. Par contre, un cuisinier ne peut mettre que l’état 2 (Prête) et un caissier ne peut mettre que l’état 3 (Livrée). Un client ne peut pas effectuer ce changement.  
**Réponse :**  
``` JSON  
    "updated": true  
```

##### Requête DELETE

`commandes/:num/delete` : Permet de supprimer une commande en fonction de son :`num`.  
**Précision :** L’accès à cette ressource est réservé aux utilisateurs possédant un token d’administration.  
**Réponse :** (exemple)  
```JSON  
{  
    "success": "Commande 9 deleted successfully"  
}  
```

#### Route Auth

Cette route sera expliquée en détail dans la partie Authentification.

## Modèles

### Présentation des modèles

#### Model utilisateurs 

C’est une classe qui centralise toutes les requêtes SQL liées à la table Utilisateur de la base de données.

##### Méthode SELECT

**getNamesOfUsersById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) et retourne un objet contenant son prénom ainsi que son nom de famille en fonction de cet identifiant.  
**Résultat :** (exemple)  
```powershell  
{ nom: 'Boss', prenom: 'Matthieu' }  
```  
**getNamesOfUsers :** C’est une méthode qui retourne un tableau d’objets qui contient le nom et le prénom de chaque utilisateur dans la base de données.  
**Résultat :** (exemple)  
```powershell  
[  
  { nom: 'Boss', prenom: 'Hugo' },  
  { nom: 'Rossi', prenom: 'Clémentine' },  
  { nom: 'RosinaAdmin', prenom: 'Matthieu' },  
  { nom: 'PirerClient', prenom: 'MikeClient' }  
…  
]  
```  
**getPasswordOfUserById :** C’est une méthode qui prend comme argument l’identifiant d’un utilisateur (`idUser : number`) et retourne le hash du mot de passe associé à cet utilisateur.   
**Résultat :** (exemple)  
```powershell  
$2b$05$V1T7Xh850j0nI78xo0un/eyrofqmmbLEp7eIFIsFjZKPOchSzieAO  
```  
**getEmailOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) et retourne son adresse e-mail en fonction de cet identifiant.   
**Résultat :** (exemple)  
```powershell  
[ { email: 'admin@pizzafast.com' } ]  
```  
**getIdOfUserByEmail :** C’est une méthode qui prend en argument l’adresse e-mail d’un utilisateur (`emailUser : string`) et retourne son identifiant.   
**Résultat :** (exemple)  
```powershell  
1  
```  
**getRoleOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) et retourne son rôle — client, admin, cuisinier ou caissier — sous forme de chaîne de caractères, en fonction de cet identifiant.  
**Résultat :** (exemple)  
```powershell  
	admin  
```  
**checkIfUsersExist :** Cette méthode reçoit en paramètre l’identifiant d’un utilisateur (`idUser : number`) et retourne `true` si un utilisateur correspondant existe dans la base de données, sinon `false`.  
 **Résultat :** (exemple)  
```powershell  
# La méthode retourne `true` si l’utilisateur existe dans la base de données, et `false` dans le cas contraire.

	true||false  
```

##### Méthode UPDATE

**setFirstNameOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) ainsi que son nouveau prénom (`newFirstName : string`), et qui permet de modifier le prénom de cet utilisateur dans la base de données.

**setLastNameOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) ainsi que son nouveau nom (`newLastName : string`), et qui permet de modifier le nom de cet utilisateur dans la base de données.

**setPasswordOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) ainsi que son nouveau mot de passe (`newPassword : string`), et qui permet de modifier le mot de passe de cet utilisateur dans la base de données.

**setEmailOfUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUser : number`) ainsi que son nouvel email (`newEmail : string`), et qui permet de modifier l’email de cet utilisateur dans la base de données.

##### Méthode INSERT

**createUser :** C’est une méthode qui prend en argument un utilisateur (`newUser : user`), ajoute ce nouvel utilisateur dans la base de données avec son prénom, son nom, son adresse e‑mail et son mot de passe, puis retourne l’identifiant (`idUser : number`) qui lui a été attribué. 

**assignRoleToUser :** Cette méthode prend en argument l’identifiant d’un utilisateur (`idUser : number`), un rôle (`role : "client" | "admin" | "cuisinier" | "caissier"`) ainsi qu’une adresse optionnelle (`address : Address`).  
L’argument `address` n’est requis que si le rôle fourni est `"client"`. Dans les autres cas, la méthode peut être utilisée sans adresse.

##### Méthode DELETE

**deleteUserById :** Cette méthode prend en argument l’identifiant d’un utilisateur (`idUser : number`) et permet de supprimer l’utilisateur correspondant de la base de données.

**clearRoleOfUserById :** Cette méthode prend en argument l’identifiant d’un utilisateur (`idUser : number`) et permet de supprimer le rôle associé à cet utilisateur dans la base de données.

#### Model Client

##### Méthode SELECT

**getVilleOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne la ville associée à ce client dans la base de données.  
**Résultat :** (exemple)  
```powershell  
[ { ville: 'Paris' } ]  
```  
**getCodePostalOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne le code postal associé à ce client dans la base de données.  
**Résultat :** (exemple)  
```powershell  
[ { codePostal: 75001 } ]  
```  
**getNomRueOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne le nom de la rue associé à ce client dans la base de données.  
**Résultat :** (exemple)   
```powershell  
[ { nomRue: 'Rue de Rivoli' } ]  
```  
**getNumeroRueOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne le numéro de rue associé à ce client dans la base de données.  
**Résultat :** (exemple)   
``` powershell  
[ { numeroRue: 12 } ]  
```  
**getPaysOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne le pays associé à ce client dans la base de données.  
**Résultat :** (exemple)   
``` powershell  
[ { numeroRue: 12 } ]  
```  
**getCommandesOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne la liste des commandes associées à ce client dans la base de données.  
 Chaque élément retourné contient le numéro de commande ainsi que la date de la commande.  
**Résultat :** (exemple)   
```powershell  
[  
  { numCommande: 1, dateCommande: 2025-12-29T16:30:00.000Z },  
  { numCommande: 6, dateCommande: 2025-12-30T15:30:00.000Z }  
]  
```  
**getHistoriqueCommandesOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) et retourne l’historique complet de ses commandes  
**Résultat :** (exemple)   
``` powershell  
[{  
    nomRecette: 'Regina',  
    quantite: 1,  
    dateCommande: 2025-12-29T16:30:00.000Z  
  },  
 …  
  {  
    nomRecette: 'Chorizo',  
    quantite: 2,  
    dateCommande: 2025-12-30T15:30:00.000Z  
  }]  
```  
**checkIfClientExistsById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUserToFind : number`) et vérifie s’il existe bien en tant que client dans la base de données.  
Elle retourne `true` si un enregistrement correspondant est trouvé, sinon `false`.

##### Méthode UPDATE

**setVilleOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) ainsi que sa nouvelle ville (`newVille : string`), et qui permet de modifier la ville associée à ce client dans la base de données.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setCodePostalOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) ainsi que son nouveau code postal (`newCodePostal : number`), et qui permet de modifier le code postal associé à ce client dans la base de données.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setNomRueOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) ainsi que son nouveau nom de rue (`newNomRue : string`), et qui permet de modifier le nom de la rue associé à ce client dans la base de données.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setNumeroRueOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) ainsi que son nouveau numéro de rue (`newNumeroRue : number`), et qui permet de modifier le numéro de rue associé à ce client dans la base de données.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.  
**setPaysOfClientById :** C’est une méthode qui prend en argument l’identifiant d’un client (`idClient : number`) ainsi que son nouveau pays (`newPays : string`), et qui permet de modifier le pays associé à ce client dans la base de données.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

##### Méthode INSERT

**createClient :** C’est une méthode qui prend en argument un nouveau client (`newClient : client`) et qui l’insère à la fois dans la table *utilisateurs* et dans la table *client*.

**assignClientToUserById :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (idUser : number) ainsi que les informations d’adresse du client (numéro de rue, nom de rue, code postal, ville et pays).  
Elle insère ces données dans la table *client* afin d’associer cet utilisateur à un profil client.  
La méthode retourne true si l’insertion a bien été effectuée, sinon false.

##### Méthode DELETE

**deleteClient :** C’est une méthode qui prend en argument l’identifiant d’un utilisateur (`idUserToDelete : number`) et supprime le client correspondant de la table *client* dans la base de données.  
Elle retourne `true` si la suppression a bien été effectuée, sinon `false`.

#### Model Recettes

##### Méthode SELECT

**getNomOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et retourne le nom de la recette correspondante depuis la table *recette* de la base de données.  
**Résultat :** (exemple)  
``` powershell  
[ { nomRecette: 'Napolitaine' } ]  
```   
**getDescriptionOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et retourne la description associée à cette recette depuis la table *recette* de la base de données.  
**Résultat :** (exemple)  
``` powershell  
[ { description: 'Sauce tomate, mozzarella, anchois, olives, câpres' }]  
```   
**getImageOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et retourne l’image associée à cette recette depuis la table *recette* de la base de données.  
**Résultat :** (exemple)  
``` powershell  
{ image: 'Margherita.jpg' }  
```   
**getPrixOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et retourne le prix associé à cette recette depuis la table *recette* de la base de données.  
**Résultat :** (exemple)  
``` powershell  
[ { prix: '11.90' } ]  
```   
**checkRecetteExistById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et vérifie si cette recette existe dans la base de données.  
 Elle retourne `true` si un enregistrement correspondant est trouvé, sinon `false`.  
**getCoutDeProductionById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et retourne le coût de production de cette recette.  
**Résultat :** (exemple)  
``` powershell  
6.40600  
``` 

##### Méthode UPDATE

**setNomOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) ainsi que son nouveau nom (`newNomRecette : string`). Elle met à jour le nom de la recette dans la table *recette*.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setDescriptionOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) ainsi que sa nouvelle description (`newDescription : string`). Elle met à jour la description de la recette dans la table *recette*.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setDisponibleOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) ainsi que sa nouvelle valeur de disponibilité (`newDisponible : boolean`). Elle met à jour le champ *estDisponible* de la recette dans la table *recette*.   
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setPrixOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) ainsi que son nouveau prix (`newPrix : number`). Elle met à jour le prix de la recette dans la table *recette*.   
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

**setImageOfRecetteById :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) ainsi que sa nouvelle image (`newImage : string`). Elle met à jour l’image de la recette dans la table *recette*.  
La méthode retourne `true` si la mise à jour a bien été effectuée, sinon `false`.

##### Méthode INSERT 

**createRecetteWithTransaction :** C’est une méthode qui permet de créer une nouvelle recette ainsi que toutes les matières premières qui lui sont associées, le tout au sein d’une même transaction SQL. Elle prend en argument le nom de la recette (`nomRecette : string`), sa description (`descriptionRecette : string`), son statut de disponibilité (`estDisponible : boolean`), son prix (`prix : number`) ainsi qu’une liste de matières premières (`matierePremieres : { idMP : number, qte : number }[]`).

##### Méthode DELETE

**deleteRecetteWithTransaction :** C’est une méthode qui prend en argument l’identifiant d’une recette (`idRecette : number`) et supprime cette recette ainsi que toutes ses dépendances au sein d’une transaction SQL.

#### Model Matière première

Cette classe centralise toutes les requêtes SQL liée à la table Matière première de la base de données

##### Méthode SELECT 

**getNameOFMatierePremiereById :** Méthode qui prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et retourne l’objet correspondant.  
**Résultat (exemple)** :  
`{ idMatierePremiere: 1, nom: 'Mozzarella', quantite: 25, unite: 'kg', prix: 6.5 }`

**getStockOfMatierePremiereById :** Méthode qui prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et retourne la quantité disponible en stock.  
**Résultat (exemple)** :  
`25`

**getPrixOfMatierePremiereById :** Méthode qui prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et retourne son prix unitaire.  
**Résultat (exemple)** :  
`6.5`

**getUniteOfMatierePremiereById :** Méthode qui prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et retourne l’unité de mesure associée (par exemple : gramme, kilogramme, litre ou unité).  
**Résultat (exemple)** :  
`kg`

**checkIfMatierePremiereExistById :** Méthode qui prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et retourne :

* `true` si la matière première existe  
* `false` sinon

**Résultat (exemple)** :  
`true || false`

#### Méthode UPDATE

**setNameOfMPById :** Cette méthode prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) ainsi que son nouveau nom (`newName : string`) et permet de modifier le nom de cette matière première dans la base de données.

**setPrixOfMPById :** Cette méthode prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) ainsi que son nouveau prix unitaire (`newPrice : number`) et permet de modifier le prix de cette matière première dans la base de données.

**setStockOfMPById :** Cette méthode prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) ainsi que sa nouvelle quantité en stock (`newStock : number`) et permet de modifier la quantité disponible de cette matière première dans la base de données.

**setUniteOfMPById :** Cette méthode prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) ainsi que sa nouvelle unité de mesure (`newUnit : string`) et permet de modifier l’unité associée à cette matière première (par exemple : gramme, kilogramme, litre ou unité).

#### Méthode INSERT

**createMatierePremiere :** Cette méthode prend en argument une matière première (`newMatierePremiere : MatierePremiere`) contenant son nom, son prix unitaire, son unité de mesure et sa quantité en stock.  
Elle permet d’ajouter cette nouvelle matière première dans la base de données et retourne l’identifiant (`idMatierePremiere : number`) qui lui a été attribué.  
**Résultat (exemple)** :  
`5`

#### Méthode DELETE

**deleteMatierePremiereById :** Cette méthode prend en argument l’identifiant d’une matière première (`idMatierePremiere : number`) et permet de supprimer la matière première correspondante de la base de données.

#### Model Commandes

Cette classe centralise toutes les requêtes ayant affaire à la table Commande ou une table liée.

##### Méthode SELECT

**getDetailsByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne les détails de la commande (nom des recettes, description et quantités).  
Utilisé dans les routes `clients/:id/historique` et `commandes/:num/recettes`.  
**Résultat :** (exemple)  
```powershell  
[  
  {  
    nomRecette: 'Margherita',  
    description: 'Sauce tomate, mozzarella, basilic',  
    quantite: 2  
  },  
  {  
    nomRecette: 'Regina',  
    description: 'Sauce tomate, mozzarella, jambon, champignons',  
    quantite: 1  
  }  
]  
```  
**getIdUserClientByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne l’identifiant du client propriétaire.  
**Résultat :** (exemple)  
```powershell  
{ idUserClient: 6 }  
```  
**getIdUserCaissierByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne l’identifiant du caissier en charge.  
**Résultat :** (exemple)  
```powershell  
{ idUserCaissier: 4 }  
```  
**getDateCommandeByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne la date de cette commande.  
**Résultat :** (exemple)  
```powershell  
{ dateCommande: 2026-01-29T13:00:41.000Z }  
```  
**getEstPayeeByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne 1 si la commande est payée, 0 sinon.  
**Résultat :** (exemple)  
```powershell  
{ estPayee: 0 }  
```  
**getStatusByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne l’état de la commande.  
**Résultat :** (exemple)  
```powershell  
{ status: 'En préparation' }  
```  
**getEstSurPlaceByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) et retourne 1 si la commande est sur place, 0 sinon.  
**Résultat :** (exemple)  
```powershell  
{ surPlace: 0 }  
```  
**getAllCommandesEnPreparation :** C’est une méthode qui ne prend aucun argument et renvoie le détail de toutes les commandes en préparation.  
**Résultat :** (exemple)  
```powershell  
[  
  {  
    num: 4,  
    nomRecette: 'Regina',  
    description: 'Sauce tomate, mozzarella, jambon, champignons',  
    quantite: 3  
  },  
  {  
    num: 6,  
    nomRecette: 'Chorizo',  
    description: 'Sauce tomate, mozzarella, chorizo, poivrons',  
    quantite: 2  
  },  
…  
]  
```

##### Méthode UPDATE

**updateStockAfterCommande :** C’est une méthode qui prend en argument le contenu d’une commande (`contenu: any`) et qui met à jour le stock des matières premières après une commande.  
Utilisée dans la route `clients/:id/newCommande`. Elle renvoie true si le stock est suffisant, sinon elle renvoie false et le stock n’est pas mis à jour. D’ailleurs, la commande est alors annulée.

**setIdUserCaissierByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) ainsi que son nouveau numéro de caissier (`newIdUserCaissier : number`), et qui permet de modifier (ou définir) le caissier assigné à cette commande.

**setEstPayeeByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) ainsi que son nouvel état de paiement (`estPayee : boolean`), et qui permet de définir (ou redéfinir) si cette commande a été payée.

**setStatusByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) ainsi que son nouvel état (`newIdStatus : number`), et qui permet de modifier l’état de cette commande. (Voir la [table Etat_commande](#table-etat_commande) dans la partie Base de données.)

**setSurPlaceByNumCommande :** C’est une méthode qui prend en argument le numéro d’une commande (`numCommande : number`) ainsi qu’un booléen (`surPlace : boolean`), et qui permet de définir (ou redéfinir) si cette commande est sur place.

##### Méthode INSERT

**createCommande :** C’est une méthode qui prend en argument un booléen (`surPlace : boolean`) et un numéro de client (`idUserClient : number`) et insère une ligne dans la table Commande. Elle renvoie le numéro de la nouvelle commande créée.

**addLigneCommande :** Cette méthode prend en argument l’identifiant d’une recette (`idRecette : number`), le numéro de commande (`numCommande : number`), et la quantité de cette recette (`quantite : number`). Elle insère ensuite une ligne dans la [table Contenir](#table-contenir).   
**Note :** Les fonctions createCommande et addLigneCommande fonctionnent ensemble dans la route `clients/:id/newCommande`. Une fois que le stock a été vérifié, on insère une nouvelle ligne de commande, puis avec l’identifiant renvoyé, on ajoute une ligne de commande pour chaque pizza commandée.

##### Méthode DELETE

**deleteLigneContenir :** Cette méthode prend en argument un numéro de commande (`numCommande : number`) et supprime de la table Contenir toutes les lignes ayant ce numéro.

**deleteCommande :** Cette méthode prend en argument un numéro de commande (`numCommande : number`) et supprime de la table Commande la ligne concernée.

**deleteCommandeWithTransaction :** Cette méthode prend en argument un numéro de commande (`numCommande : number`). Elle utilise un système de transaction (où si une ligne de code échoue, tout est annulé).  
Elle utilise les fonctions deleteLigneContenir et deleteCommande, et donc supprime les lignes des 2 tables.  
**Note :** Après la suppression d’une commande, le stock des matières premières n’est **pas** remis à jour.

#### Models Admin, Caissier, Cuisinier

Ces 3 modèles ont 4 fonctions en commun :

##### Méthode SELECT

**checkIf…ExistsById :** Cette méthode prend en argument un identifiant d’utilisateur (`idUserToFind : number`) et vérifie s’il existe dans la table concernée.

##### Méthode INSERT

**create… :** Cette méthode prend en argument un utilisateur avec l’interface *user* (`newUser : user`), puis crée un admin, un cuisinier ou un caissier en utilisant une transaction. Elle ajoute d’abord une ligne dans la table Utilisateurs, puis dans la table fille concernée.

**assign…ToUserById :** Cette méthode prend en argument un identifiant d’utilisateur (`idUser : number`) et ajoute une ligne seulement dans la table Admin, Caissier ou Cuisinier.

##### Méthode DELETE

**delete… :** Cette méthode prend en argument un identifiant d’utilisateur (`idUserToDelete : number`) et le supprime de la table concernée.

## Librairie 

### Présentation des librairies  

- bcrypt : Permet de hasher et vérifier des mots de passe.  
- body-parser : Analyse le corps des requêtes HTTP.  
- express : Framework pour créer des API et serveurs web.  
- jsonwebtoken : Gère la création et la vérification de tokens JWT.  
- multer : Gère l’upload de fichiers via HTTP.  
- mysql : Client MySQL pour Node.js.  
- mysql2 : Version améliorée et plus rapide du client MySQL.  
- validator : Valide et nettoie des chaînes de caractères.  
- nodemon : Relance automatiquement le serveur lors des modifications.  
- ts-node : Exécute directement du TypeScript sans compilation préalable.  
- tsx : Lance du TypeScript avec un temps de démarrage très rapide.

## Règle de nommage

###  📋 Conventions de Nommage

####  🗂️ Fichiers et Dossiers

| Type   | Convention                  | Exemple |  
|--------|-----------------------------|---------|  
| Routes | camelCase + Route.ts        | utilisateursRoute.ts, clientRoute.ts |  
| Models | camelCase + Model.ts        | utilisateursModel.ts, recetteModel.ts |  
| Config | camelCase + Config.ts       | dbConfig.ts |  
| Types  | camelCase.ts                | types.ts |

---

####  🏷️ Classes

| Type   | Convention                                   | Exemple |  
|--------|----------------------------------------------|---------|  
| Routes | camelCase + Route (minuscule au début)       | clientRoutes, utilisateursRoute, commandeRoute |  
| Models | camelCase + Model (minuscule au début)       | clientModel, utilisateursModel, recetteModel |

---

#### 🔤 Variables et Fonctions

| Type                | Convention                         | Exemple |  
|---------------------|------------------------------------|---------|  
| Variables locales   | camelCase                          | userIdToken, newVille, idParams, role |  
| Constantes          | camelCase                          | authorization, missingFields, roleValid |  
| Fonctions / Méthodes| camelCase                          | getVille(), updateName(), setVilleOfClientById() |  
| Méthodes async      | camelCase (avec async)             | getNamesOfUsersById(), getRoleOfUserById() |

---

#### 🗄️ Base de Données

| Type     | Convention                    | Exemple |  
|----------|-------------------------------|---------|  
| Tables   | PascalCase ou snake_case      | Utilisateur, matiere_premiere |  
| Colonnes| camelCase                     | idUser, nomRecette, estDisponible, codePostal |  
| IDs      | id + NomEntité                | idUser, idRecette, idMP, idClient |

---

####  📦 Paramètres et Props

| Type                   | Convention                                   | Exemple |  
|------------------------|----------------------------------------------|---------|  
| Paramètres de route    | camelCase avec préfixe `new` pour updates    | :newVille, :newName, :newPrix, :id |  
| Paramètres de fonction | camelCase                                   | idUser, newFirstName, newPassword |  
| Body parameters        | camelCase                                   | firstName, lastName, email, addressData |

---

####  🔐 Interfaces et Types

| Type        | Convention                          | Exemple |  
|-------------|-------------------------------------|---------|  
| Interfaces  | camelCase (minuscule au début)      | user, client, address |  
| DTOs        | PascalCase + DTO                    | RegisterClientDTO, RegisterUserDTO |

---

#### 📝 Constantes de Messages

| Type                | Convention                     | Exemple |  
|---------------------|--------------------------------|---------|  
| Messages d’erreur   | String literals en anglais     | "Authorization header missing", "Invalid id parameter" |  
| Messages de succès  | String literals en anglais     | "Update successful", "Recipe created successfully" |

### Préfixes de méthodes :

get : pour récupérer des données  
set : pour modifier des données  
update : pour les routes de mise à jour  
check : pour les vérifications d'existence ou de condition  
create : pour créer de nouvelles entités  
delete : pour supprimer des entités

### Abréviations courantes :

MP = Matière Première (idMP, getNameOfMPById)  
id = Identifiant (toujours en minuscule sauf dans idUser, idRecette)  
num = Numéro (pour les commandes)

### Structure des noms de méthodes :

Format : verbe + propriété + By + critère  
Exemples : getVilleOfClientById, setNomRueOfClientById, getRoleOfUserById

## Config

Pour lancer le projet 

- Installer MySQL.  
- Utiliser un compte root sans mot de passe.  
- S’assurer que rien ne tourne sur le port 2000 en localhost.  
- Créer la base de données pizzafast et importer les fichiers [structure.sql](./data/structure.sql) et [donnees.sql](./data/donnees.sql).

- Après avoir fait un *git clone* de l’API, faire :  
  ```powershell  
  npm install  
  ```  
-  Puis lancer le serveur Express avec :   
  ```powershell  
  npm run dev  
  ``` 

Si ça fonctionne affiche correct :   
```powershell  
> pizzafast@1.0.0 dev  
> nodemon --exec tsx serveur.ts

[nodemon] 3.1.11  
[nodemon] to restart at any time, enter `rs`  
[nodemon] watching path(s): *.*  
[nodemon] watching extensions: ts,json  
[nodemon] starting `tsx serveur.ts`  
App is listening on port 2000 !  
Connecté à MySQL avec succès !  
```  
Si le message dans le terminal est identique, exécuter cette commande pour tester dans un autre terminal ou sur Postman :  
```powerShell  
curl -Method POST `  
     -Uri "http://localhost:2000/auth/register/admin" `  
     -Headers @{ "Content-Type" = "application/x-www-form-urlencoded" } `  
     -Body @{  
        email     = "admin@gmail.com"  
        firstName = "MatthieuAdmin"  
        lastName  = "RosinaAdmin"  
        password  = "PizzaFast123"  
     }  
```  
Si ça fonctionne :  
```powerShell  
Content           : {"success":"User registered successfully"}  
```

### 

## Authentification

### Route auth

Cette route gère à la fois la création de comptes utilisateurs — incluant les rôles client, admin, caissier et cuisinier, ainsi que l’authentification (connexion) des utilisateurs.

`auth/register/…` : ces routes sont au nombre de quatre. Elles permettent la création de comptes utilisateurs pour chacun des rôles disponibles (client, admin, caissier, cuisinier).  
**Précision**: Toutes ces routes nécessitent un jeton d’accès appartenant à un administrateur, à l’exception de la route dédiée au rôle *client*, qui est accessible sans authentification. Si le rôle choisi est client alors le champ addressData est obligatoire.  
**Body(exemple):**  
```JSON  
{"newClient": {  
    "firstName": "MikeClient",  
    "lastName": "PirerClient",  
    "email": "mikeclient@pirer.com",  
    "password": "password123",  
    "addressData": {  
      "numeroRue": 123,  
      "nomRue": "Rue des Lilas",  
      "codePostal": 92000,  
      "ville": "Lyon",  
      "pays": "France"  
    }}}  
```

`auth/login` : Cette route permet l’authentification d’un utilisateur auprès de l’API. Lorsqu’un utilisateur fournit des identifiants valides, la route renvoie un jeton d’accès (token JWT) qui sera utilisé pour authentifier les requêtes suivantes.  
**Body (exemple)**  
```JSON  
{  
  "email": "admin@gmail.com",  
  "password": "PizzaFast123"  
}  
```

## Gestion des erreurs 

| Catégorie              | Code | Message                                                     | Description |  
|------------------------|------|-------------------------------------------------------------|-------------|  
| Authentification       | 401  | Authorization header missing                                | L’en-tête d’autorisation n’est pas présent dans la requête |  
| Authentification       | 401  | Invalid or expired token                                    | Le token JWT est invalide ou a expiré |  
| Autorisation           | 403  | Unauthorized access                                         | L’utilisateur n’a pas de rôle valide dans le système |  
| Autorisation           | 403  | You do not have permission to access this resource.         | L’utilisateur n’a pas les droits nécessaires pour accéder à cette ressource |  
| Autorisation           | 403  | You do not have permission to make this operation.          | L’utilisateur n’a pas les droits nécessaires pour effectuer cette opération |  
| Validation             | 400  | Invalid id parameter                                        | Le paramètre ID fourni n’est pas un nombre valide |  
| Validation             | 400  | Invalid matiere premiere data                               | Les données de matière première sont invalides (ID manquant ou quantité ≤ 0) |  
| Validation             | 400  | Matiere premiere with id {idMP} does not exist              | La matière première spécifiée n’existe pas dans la base de données |  
| Validation             | 400  | Missing required fields                                     | Des champs obligatoires sont manquants dans la requête |  
| Ressource non trouvée  | 404  | User not found or update failed                             | L’utilisateur n’existe pas ou la mise à jour a échoué |  
| Ressource non trouvée  | 404  | { error: false }                                            | L’utilisateur n’existe pas (vérification d’existence) |  
| Ressource non trouvée  | 404  | No orders are currently being prepared                      | Aucune commande n’est actuellement en préparation |  
| Serveur                | 500  | Server error                                                | Erreur générique du serveur lors du traitement de la requête |  
| Succès                 | 200  | { success: "Update successful" }                            | Mise à jour effectuée avec succès |  
| Succès                 | 200  | { success: true }                                           | Opération réussie (vérification d’existence) |  
| Succès                 | 201  | { success: "Recipe created successfully", idRecette: number } | Recette créée avec succès, retourne l’ID de la nouvelle recette |