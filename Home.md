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
### Emprunts
#### Scénario 1 | Emprunt d’un livre sans être client 
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter  | Il se rend au guichet  |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant | 
| Antoine n’a pas emprunté de livre auparavant | Loïc crée un nouvel utilisateur dans l’application | 
| Loïc effectue l’emprunt du livre pour Antoine | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté | 

#### Scénario 2 | Emprunt de plusieurs livres sans être client
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter plusieurs livres |
| Antoine trouve les livres qu’il veut emprunter | Il se rend au guichet |
| Antoine présente les livres qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine n’a pas emprunté de livre auparavant | Loïc crée un nouvel utilisateur dans l’application |
| Loïc effectue l’emprunt des livres pour Antoine | Les livres sont maintenant notés comme « empruntés » dans la base de données |
| Loïc confie les livres empruntés à Antoine | Antoine sort de la bibliothèque avec ses livres empruntés |

#### Scénario 3 | Emprunt d’un livre en étant client, sans retard ou amende
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui n’a pas de retard de rendu, ni d’amende ouverte | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté |

#### Scénario 4 | Emprunt d’un livre en étant client, avec retard
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui est en retard sur le rendu d’un livre | L’emprunt ne peut pas être effectué |
| Antoine n’a pas sur lui le livre qu’il doit rendre | Antoine sort de la bibliothèque sans son livre emprunté |

#### Scénario 5 | Emprunt d’un livre en étant client, avec retard, et rendu
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui est en retard sur le rendu d’un livre | L’emprunt ne peut pas être effectué |
| Antoine a sur lui le livre à rendre | Il le présente à Loïc, et effectue le rendu, en payant une amende pour le retard |
| Loïc effectue l’emprunt du livre pour Antoine, qui n’a plus de retard ni d’amende | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté |

#### Scénario 6 | Emprunt d’un livre en étant client, avec amende
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui a une amende ouverte | L’emprunt ne peut pas être effectué |
| Antoine paie l’amende ouverte | Loïc réceptionne le paiement et ferme l’amende |
| Loïc effectue l’emprunt du livre pour Antoine, qui n’a plus de retard ni d’amende | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté |

#### Scénario 7 | Emprunt d’un livre en étant client, avec amende, sans paiement
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui a une amende ouverte | L’emprunt ne peut pas être effectué |
| Antoine ne paie pas l’amende ouverte | Antoine sort de la bibliothèque sans son livre emprunté |

#### Scénario 8 | Emprunt d’un livre pour adulte en étant client, en étant majeur
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc constate que le livre qu’Antoine veut emprunter est un livre pour adulte | Il vérifie l’âge d’Antoine, qui est majeur |
| Loïc effectue l’emprunt du livre pour Antoine, qui n’a pas de retard de rendu, ni d’amende ouverte | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté |

#### Scénario 9 | Emprunt d’un livre pour adulte en étant client, sans être majeur
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc constate que le livre qu’Antoine veut emprunter est un livre pour adulte | Il vérifie l’âge d’Antoine, qui n’est pas majeur, l’emprunt ne peut donc pas être effectué |
| Loïc informe Antoine qu’il ne peut pas lui louer de livre pour adulte, étant donné qu’Antoine est mineur | Antoine sort de la bibliothèque |

### Rendu
#### Scénario 1 | Rendu d’un livre
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut rendre un livre emprunté et se rend au guichet |
| Antoine présente le livre qu’il veut rendre à l’employé (Loïc) qui se trouve au guichet | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue le rendu du livre pour Antoine, qui est dans les temps | Le livre est maintenant noté comme « disponible » dans la base de données |
| Loïc informe Antoine qu’il n’a pas d’autre livre à rendre, ni d’amende ouverte | Antoine sort de la bibliothèque |

#### Scénario 2 | Rendu de plusieurs livres
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut rendre plusieurs livres empruntés et se rend au guichet |
| Antoine présente les livres qu’il veut rendre à l’employé (Loïc) qui se trouve au guichet | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue le rendu des livres pour Antoine, qui est dans les temps | Les livres sont maintenant notés comme « disponible » dans la base de données |
| Loïc informe Antoine qu’il n’a pas d’autre livre à rendre, ni d’amende ouverte | Antoine sort de la bibliothèque |

#### Scénario 4 | Rendu d’un livre, avec d’autres livres à rendre
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut rendre un livre emprunté et se rend au guichet |
| Antoine présente le livre qu’il veut rendre à l’employé (Loïc) qui se trouve au guichet | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue le rendu du livre pour Antoine, qui est dans les temps | Le livre est maintenant noté comme « disponible » dans la base de données |
| Loïc informe Antoine qu’il a d’autres livres à rendre, mais qu’il n’a pas de retard, ni d’amende ouverte | Antoine sort de la bibliothèque |

#### Scénario 5 | Rendu d’un livre en retard
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut rendre un livre emprunté et se rend au guichet |
| Antoine présente le livre qu’il veut rendre à l’employé (Loïc) qui se trouve au guichet | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue le rendu du livre pour Antoine, qui est en retard | Le livre est maintenant noté comme « disponible » dans la base de données et une amende est ouverte |
| Loïc informe Antoine que le rendu a été effectué avec du retard et qu’une amende a été ouverte | Loïc détaille le montant de l’amende à Antoine |
| Antoine paie l’amende ouverte | Loïc réceptionne le paiement et ferme l’amende |
| Loïc informe Antoine qu’il n’a pas d’autre livre à rendre, ni d’amende ouverte | Antoine sort de la bibliothèque |

#### Scénario 6 | Rendu d’un livre endommagé
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut rendre un livre emprunté et se rend au guichet |
| Antoine présente le livre qu’il veut rendre à l’employé (Loïc) qui se trouve au guichet | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue le rendu du livre pour Antoine, et constate que le livre est endommagé | Le livre est maintenant noté comme « disponible » dans la base de données, l’état du livre est mis à jour et une amende est ouverte |
| Loïc informe Antoine que le livre rendu a été endommagé et qu’une amende a été ouverte | Loïc détaille le montant de l’amende à Antoine |
| Antoine paie l’amende ouverte | Loïc réceptionne le paiement et ferme l’amende |
| Loïc informe Antoine qu’il n’a pas d’autre livre à rendre, ni d’amende ouverte | Antoine sort de la bibliothèque |

### Recherche de livres
#### Scénario 1 | Recherche d’un livre
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine demande à l’employé (Loïc) si la bibliothèque possède le livre qu’il cherche | Loïc recherche le livre mentionné par Antoine |
| Loïc trouve le livre, informe Antoine qu’il est disponible et lui indique l’emplacement du livre | Antoine va chercher le livre à l’endroit indiqué |
| Antoine présente le livre qu’il veut emprunter à l’employé (Loïc) qui se trouve au guichet | Loïc lui demande s’il a déjà emprunté un livre auparavant |
| Antoine a déjà emprunté un livre auparavant | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc effectue l’emprunt du livre pour Antoine, qui n’a pas de retard de rendu, ni d’amende ouverte | Le livre est maintenant noté comme « emprunté » dans la base de données |
| Loïc confie le livre emprunté à Antoine | Antoine sort de la bibliothèque avec son livre emprunté |

#### Scénario 2 | Recherche d’un livre déjà emprunté
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine demande à l’employé (Loïc) si la bibliothèque possède le livre qu’il cherche | Loïc recherche le livre mentionné par Antoine |
| Loïc trouve le livre, mais informe Antoine qu’il n’est pas disponible, car quelqu’un l’a déjà emprunté | Antoine sort de la bibliothèque |

#### Scénario 3 | Recherche d’un livre non disponible
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut emprunter un livre |
| Antoine trouve le livre qu’il veut emprunter | Il se rend au guichet |
| Antoine demande à l’employé (Loïc) si la bibliothèque possède le livre qu’il cherche | Loïc recherche le livre mentionné par Antoine |
| Loïc ne trouve pas le livre et informe Antoine que la bibliothèque ne possède pas le livre | Antoine sort de la bibliothèque |

### Prolongement de délai de rendu
#### Scénario 1 | Demande de prolongement de délai de rendu, sans retard
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut prolonger le délai de rendu d’un livre qu’il a emprunté |
| Antoine se rend au guichet et informe l’employé (Loïc) qu’il souhaite prolonger un délai de rendu | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc trouve le livre mentionné sur le profil d’Antoine et constate qu’il n’y a pas de retard sur le rendu | Il prolonge le délai de rendu du livre |
| Loïc informe Antoine que le délai de rendu du livre a été prolongé | Antoine sort de la bibliothèque |

#### Scénario 2 | Demande de prolongement de délai de rendu, avec retard
| Action | Réaction |
| ----------- | ----------- |
| Antoine se rend à la bibliothèque | Il veut prolonger le délai de rendu d’un livre qu’il a emprunté |
| Antoine se rend au guichet et informe l’employé (Loïc) qu’il souhaite prolonger un délai de rendu | Loïc sélectionne l’utilisateur correspondant à Antoine |
| Loïc trouve le livre mentionné sur le profil d’Antoine et constate que la date de rendu est déjà atteinte | Il prolonge le délai de rendu du livre et une amende est ouverte pour les jours de retard comptabilisés |
| Loïc informe Antoine que le délai de rendu du livre a été prolongé, mais qu’une amende a été ouverte car il était en retard | Antoine sort de la bibliothèque |

### Administration sur la base de données
#### Scénario 1 | Ajout d’un livre dans la base de données
| Action | Réaction |
| ----------- | ----------- |
| L’administrateur Vitor se connecte sur l’application | Il veut ajouter un livre que la bibliothèque vient d’ajouter en rayons |
| Vitor inscrit les informations relatives au livre dans le système | Le livre est ajouté à la base de données |
| Vitor n’a plus d’actions à effectuer | Il se déconnecte de l’application |

#### Scénario 2 | Suppression d’un livre dans la base de données
| Action | Réaction |
| ----------- | ----------- |
| L’administrateur Vitor se connecte sur l’application | Il veut retirer un livre de la base de données car il n’est plus en état d’être loué |
| Vitor recherche le livre en question et le supprime dans l’application | Le livre est retiré de la base de données |
| Vitor n’a plus d’actions à effectuer | Il se déconnecte de l’application |

#### Scénario 3 | Modification d’un livre dans la base de données
| Action | Réaction |
| ----------- | ----------- |
| L’administrateur Vitor se connecte sur l’application | Il veut modifier les informations d’un livre car il a remarqué une erreur dans le système |
| Vitor recherche le livre en question et modifie les informations dans l’application | Les informations du livre sont modifiées dans la base de données |
| Vitor n’a plus d’actions à effectuer | Il se déconnecte de l’application |

# Semaine 4
## Grève

# Semaine 5
Debut de la programation
- Interface
- ORM
- Classes
# Semaine 6
continuation de la programmation
- Interface
- ORM
- Classes
# Semaine 7
- Fin de la programmation de l'orm 
- Début des interactions backend/front
# Semaine 8 
## fonctionnalité ajoutée
- rechercher
- nouveau client
- LogIn
- gestion de livre (créer, modifier, supprimer)
- Emprunt

## fonctionnalité manquante
- Rendre un livre
- étendre l'emprunt
- droit lié a l'employé
- donnée des table étrangère