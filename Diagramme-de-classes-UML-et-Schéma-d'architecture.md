# Diagramme de classes UML

![Diagramme de classes UML](https://github.com/Correba/Projet_Dev2/blob/main/Diagramme/Classe%20UML.png)

**Explicatif :**

La classe Enquête est la classe principale de l'appliction, elle représente une enquête. Elle contient 4 attributs : nom qui est le nom de l'enquête, preuve qui est une liste contenant toutes les preuves relatives à l'enquête, personnage qui est une liste contenant toutes les personnes relatives à l'enquête, et etat qui est un indicateur d'état de l'enquête.

La classe Personne représente une personne. Elle contient 4 attributs : nom qui est le nom de la personne, prenom qui est le prénom de la personne, date_naissance qui est la date de naissance de la personne, et sexe qui est le sexe de la personne.

La classe Suspect hérite de la classe Personne et représente un suspect. Elle contient 7 attributs : les 4 provenenant de la classe Personne, photo qui est une photo du suspect, suspicion qui explique pourquoi il est un suspect, et casier qui est une photo de son casier.

La classe Coupable hérite de la classe Suspect et représente un coupable. Elle contient 9 attributs : les 4 provenenant de la classe Personne, les 3 provenant de la classe Suspect, motivation qui explique pourquoi il a commit le crime, et relation_victime qui explique comment il connait sa victime.

La classe Temoin hérite de la classe Personne et représente un témoin. Elle contient 6 attributs : les 4 provenenant de la classe Personne, temoignage qui explique ce qu'il a vu ou entendu, et contact qui est un moyen de le contacter (téléphone, mail, ...)

La classe Victime hérite de la classe Temoin et représente une victime. Elle contient 8 attributs : les 4 provenenant de la classe Personne, les 2 provenant de la classe Temoin, condition qui explique dans quel état elle est physiquement et psychologiquement, et circonstances qui explique dans quelles circonstances elle se trouvait lors du crime.

# Schéma d'architecture

![Schéma d'architecture](https://github.com/Correba/Projet_Dev2/blob/main/Diagramme/schema_architecture.png)

**Explicatif :**

L'utilisateur pourra utiliser l'application à partir de son poste d'ordinateur à son bureau. L'application utilisera une base de données qui stockera les informations relatives aux enquêtes telles que leur nom, preuves, suspects, indicateur d'état, ...