# Projet POO - Gestionaire de bibliothèque
## objectif du projet
- créer une application pour gérer une bibliothèque
# Semaine 1
### Lier une base de données locale en Programmation Orientée Objet (POO) (Python)

#### Etapes principales

##### Utiliser SQLite comme moteur local
SQLite est directement intégré à Python via le module `sqlite3`.
Les données sont enregistrées dans un simple fichier local (`.db`).

##### Créer une classe pour gérer la base
Cette classe s’occupe d’ouvrir la connexion et de l’exécuter les requêtes SQL (`INSERT`, `SELECT`, `UPDATE`, `DELETE`).
Elle contient aussi une méthode pour fermer proprement la connexion à la fin du programme.

##### Créer les classes représentant les entités
Chaque table de la base devient une classe (PublishingHouse, Book, Employee, Customer, Author).
Les attributs de la classe correspondent aux colonnes de la table.
Les méthodes permettent d’ajouter, modifier, supprimer ou lire des données dans la base.

##### Utiliser les classes dans le programme principal
- Ouvrir la connexion à la base.
- Créer des objets à partir des classes et les enregistrer dans la base.
- Consulter ou modifier les données via ces objets.
- Fermer la connexion avant de quitter le programme

### MCD / MLD V1.0
![alt MCDV1](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/mcd_V_1.0.png)

![alt MLDV1](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/mld_V_1.0.png)

# Semaine 2
## Maquette de l'interface
![alt Maquette interface](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/MaquetteInterfaceV1.0.png)
## MCD / MLD V2.0
### Modif
- Les auteurs n'ont pas besoin d'avoir une adresse e-mail.
- Ajout de la couverture(img) pour qu l'on puisse l'afficher dans l'app.
- Ajout de la date de naissance pour que l'on puisse svaoir si l'utilisateur peut lire certains livres ainsi que un statut pour ca.
- Ajout d'un booléan si le livre est diponible.
- Suppression de la classe intérmédiaire
![alt Maquette interface](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/mcd_library_V2.0.png)
![alt Maquette interface](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/mld_library_V2.0.png)
## Schéma de classe
![alt Maquette interface](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/SchemaClasse.png)

# Semaine 3
## Maquette V2.0
### Modif
#### ajout
- page pour gérer les livres (Ajouter, Modifier, Supprimer) + fenêtre
- fenêtre de connexion pour les employers

![alt Maquette interface](https://github.com/CedricJankiewicz/LibraryManager/blob/main/Rendu/MaquetteInterfaceV2.0.png)

## Scenarii
### emprunt
#### Scénario 1 | Emprunt d’un livre sans être client 
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter  | Il se rend au guichet  |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant | 
| Antoine n’a pas emprunté de livre auparavant | Loïc crée un nouvel utilisateur dans l’application | 
| Loïc effectue l’emprunt du livre pour Antoine | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté | 
