# Présentation du client
Le client **MARTIN DURANT** fait partie des effectifs de la police de Bruxelles depuis quinze ans, ce qui lui a valu le titre d'inspecteur. Le client est un passionné de films policiers, portant un intérêt particulier à l'art de déduire l'identité du coupable à travers les preuves mises à sa disposition.  

# Présentation du projet
### **Contexte**  
Le client exprime le besoin d'un outil pour l'assister dans ses enquêtes. Il désire avoir la capacité de filtrer l'excès d'informations reçues à chaque enquête, informations qui ne sont généralement pas classées et sont très probablement en grande partie non pertinentes. Pour répondre à ce besoin, le client a sollicité l'expertise de **ALEXANDRE BRUGGER**, **HUGO TROONBEECKX**, et **MATEO VERBIEST**.  

### **Objectifs**  
Le projet doit permettre l'encodage de nouvelles enquêtes ainsi que de leurs preuves ou de toute autre information correspondante. Une fois ces informations encodées, le programme doit être capable de trouver et de signaler les possibles corrélations entre elles. L'une des parties les plus importantes de ce projet est l'encodage et la manipulation correcte des preuves, qui ne sont pas toutes de la même nature. Le projet devrait être capable de trier ces informations selon certains critères tels que la date à laquelle elles se sont produites ou même le lieu.

# Profil des utilisateurs
L'utilisateur principal de ce projet est le client **MARTIN DURANT**. Il ne possède aucune connaissance en programmation Python et n'est donc pas en mesure de prendre en charge le programme après son déploiement. Cependant, il bénéficie d'une vaste expertise dans le domaine des enquêtes criminelles grâce à ses quinze années d'expérience en tant qu'inspecteur au sein de la police de Bruxelles.  

# Fonctionnalités
### Affichage des enquêtes

**Description :** L'outil regroupe et affiche sur une interface graphique toutes les enquêtes de l'inspecteur. Chaque enquête est accompagnée d'un indicateur d'état pour connaitre l'avancement de celle-ci. L'inspecteur peut donc différencier ses enquêtes en cours de ses enquêtes terminées.

**Type d'utilisateur :** Les inspecteurs

**Priorité :** Haute

### Encodage des évidences d'une enquête

**Description :** L'outil permet d'encoder et de regrouper des preuves, suspects, lieux, photos, objets, empreintes, interrogatoires, enregistrements audio, ou encore des échantillons ADN dans un dossier sur une enquête. Toutes ces informations sont affichées et sont donc visibles par l'inspecteur lorsqu'il entre dans le dossier portant sur l'enquête sur laquelle il travaille.

**Type d'utilisateur :** Les inspecteurs

**Priorité :** Haute


### Générateur de graphiques

**Description :** L'outil est équipé d'un générateur de graphiques qui permet de faire des liens/corrélations entre les différents éléments dont l'inspecteur dispose sur son enquête. Cela lui permet de récolter de nouvelles pistes qui pourrait le faire avancer sur son enquête.

**Type d'utilisateur :** Les inspecteurs

**Priorité :** Moyenne

### Chronologie des évènements

**Description :** L'outil propose une interface qui montre la chronologie des évènements survenus lors d'une enquête. Cela permet à l'enquêteur de réorganiser son travail et à potentiellement trouver de nouvelles pistes.

**Type d'utilisateur :** Les inspecteurs

**Priorité :** Moyenne

# Exigences non fonctionnelles
- L'esthétique du programme est conçue dans le style de la police ou de Sherlock, afin de le distinguer plus aisément des autres.

- Les enquêtes en cours sont accompagnées d'un afficheur d'état, offrant la possibilité de suivre leur progression.

# Contraintes
Le client requiert le développement du projet en langage Python.

# Gestion du projet
### **Modèle de développement**  
Le projet sera développé en suivant la méthodologie SCRUM de l'approche Agile. Au cours de la première semaine du projet, une version minimale viable (MVP) sera élaborée. Cette étape a pour objectif de démontrer le fonctionnement de l'application et se qu'elle peut apporter au client. 
  
### **Plan du projet**  
Le projet doit être terminer pour mi décembre 2023. Le projet sera développer en itération de une semaine et trois reunion seront organisez pour discuter de l'avancement du projet.  
> **Semaine I :** Un cahier des charges et une première reunion avec le client sera réaliser.  
> **Semaine II :** Réalisation de la MVP et demonstration de son fonctionnement au client.  
> **Semaine III :** Réalisation et présentation d'un schéma UML du projet.  
> **Semaine IV :** Réalisation des fonctionnalités principales du projet et mise au point avec le client.  
> **Semaine V :** Démonstration du fonctionnement du programme au client et premières corrections éventuelle.  
> **Semaine VI :** Test plus approfondi du programme et correction de bug.  
> **Semaine VII :** Déploiement du projet et reunion avec le client.  

### **MVP**  
Pour la première itération de ce projet, nous développerons un programme simple qui pourra présenter adéquatement l'essence du projet. Cette itération consistera à encoder, via une interface en ligne de commande, de nouvelles enquêtes ainsi que les photos en guise de preuves. Pour encoder l'enquête et ses preuves, l'utilisateur remplira un formulaire dans lequel le nom de l'enquête et les preuves en photos seront demandés. Une fois le formulaire envoyé, le programme aura la possibilité d'afficher les enquêtes et les autres informations encodées.
L'affichage consistera en un tableau où chaque ligne contient le nom de l'enquête ainsi que l'état de l'enquête. L'utilisateur pourra rentrer dans l'enquête en cliquant sur la ligne de l'enquête, dans laquelle il veut travaillé, et dans ce dossier se trouvera un fichier texte qui contient la date à laquelle l'enquête a été encodée, les photos en guise de preuves et le nom du ou des suspect(s).