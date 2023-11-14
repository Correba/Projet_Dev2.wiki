# Diagramme de classes UML

![Diagramme de classes UML](https://github.com/Correba/Projet_Dev2/blob/main/Diagramme/Classe%20UML.png)

### Explicatif

La classe **"Enquête"** est la classe principale de l'application, elle représente une enquête. Elle contient 4 attributs : **"nom"**, qui est le nom de l'enquête, **"preuve"**, qui est une liste contenant toutes les preuves relatives à l'enquête, **"personnage"**, qui est une liste contenant toutes les personnes relatives à l'enquête, et **"etat"**, qui est un indicateur d'état de l'enquête.

***

La classe **"Personne"** représente une personne. Elle contient 4 attributs : **"nom"**, qui est le nom de la personne, **"prenom"**, qui est le prénom de la personne, **"date_naissance"**, qui est la date de naissance de la personne, et **"sexe"**, qui est le sexe de la personne.

La classe **"Suspect"** hérite de la classe **"Personne"** et représente un suspect. Elle contient 7 attributs : les 4 provenant de la classe **"Personne"**, **"photo"**, qui est une photo du suspect, **"suspicion"**, qui explique pourquoi il est un suspect, et **"casier"**, qui est une photo de son casier.

La classe **"Coupable"** hérite de la classe **"Suspect"** et représente un coupable. Elle contient 9 attributs : les 4 provenant de la classe **"Personne"**, les 3 provenant de la classe **"Suspect"**, **"motivation"**, qui explique pourquoi il a commis le crime, et **"relation_victime"**, qui explique comment il connaît sa victime.

La classe **"Temoin"** hérite de la classe **"Personne"** et représente un témoin. Elle contient 6 attributs : les 4 provenant de la classe **"Personne"**, **"temoignage"**, qui explique ce qu'il a vu ou entendu, et **"contact"**, qui est un moyen de le contacter (téléphone, mail, ...).

La classe **"Victime"** hérite de la classe **"Temoin"** et représente une victime. Elle contient 8 attributs : les 4 provenant de la classe **"Personne"**, les 2 provenant de la classe **"Temoin"**, **"condition"**, qui explique dans quel état elle est physiquement et psychologiquement, et **"circonstances"**, qui explique dans quelles circonstances elle se trouvait lors du crime.

***

La classe **"Preuve"** représente une preuve. Elle contient 3 attributs : **"nom"**, qui est le nom de la preuve, **"description"**, qui explique ce qu'est la preuve, et **"date"**, qui est la date à laquelle la preuve a été trouvée.

La classe **"Enregistrement"** hérite de la classe **"Preuve"** et représente un enregistrement audio ou un interrogatoire. Elle contient 5 attributs : les 3 provenant de la classe **"Preuve"**, **"fichier"**, qui contient l'enregistrement, et **"type"**, qui permet de savoir s'il s'agit d'un enregistrement audio ou d'un interrogatoire.

La classe **"Photo"** hérite de la classe **"Preuve"** et représente une photo. Elle contient 4 attributs : les 3 provenant de la classe **"Preuve"**, et **"lieu"**, qui permet de savoir où la photo a été prise.

La classe **"Objet"** hérite de la classe **"Preuve"** et représente un objet. Elle contient 4 attributs : les 3 provenant de la classe **"Preuve"**, et **"lieu"**, qui permet de savoir où l'objet a été trouvé.

La classe **"Echantillon"** hérite de la classe **"Preuve"** et représente un échantillon. Elle contient 6 attributs : les 3 provenant de la classe **"Preuve"**, **"etat"**, qui permet de savoir si l'échantillon a déjà été analysé ou pas, **"fichier"**, qui est un fichier contenant des informations sur l'échantillon, et **"resultat"**, qui est le résultat de l'analyse.

# Schéma d'architecture

![Schéma d'architecture](https://github.com/Correba/Projet_Dev2/blob/main/Diagramme/schema_architecture.png)

### Explicatif

L'utilisateur pourra utiliser l'application à partir de son poste d'ordinateur à son bureau. L'application utilisera une base de données qui stockera les informations relatives aux enquêtes telles que leur nom, preuves, suspects, indicateur d'état, ...