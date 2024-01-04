# Table des matières
> [I. Architecture Existante](#1) <br>
> [II. Organisation du Programme](#2) <br>
> [III. Pistes d'évolutions à moyen terme](#3) <br>

# I. Architecture Existante <a name="1"/>

Voici un diagramme expliquant l'architecture existante de l'application.

```
app/
|-- data/                  # Répertoire destiné au stockage de fichiers de données. (les cours au format .cru)
|   |-- ...
|-- package.json           # Fichier métadonnées décrivant le projet Node.js, ses dépendances et scripts.
|-- package-lock.json      # Fichier généré par npm assurant la reproductibilité des installations en enregistrant les versions exactes des dépendances.
|-- node_modules/          # Dossier contenant les modules npm installés.
|   |-- ...
|-- LICENSE                # Fichier spécifiant les conditions de distribution du projet.
|-- README.md              # Fichier de documentation fournissant des informations sur l'installation, l'utilisation et d'autres détails du projet.
|-- reservation.json       # Enregistrement des réservations des salles effectuées par les utilisateurs
|-- Parser.js              # Permet de parser les fichier du dossier app/data, pour les transformer en objet utilisable en JavaScript
|-- creneau.js             # Structure des créneaux, une fois parser
|-- cour.js                # Structure des cours, une fois parser
|-- main.js                # Point de départ de l'application

```



# II. Organisation du Programme <a name="2"/>

**`main.js`:**
* Contient toutes les fonctionnalité codé chacune dans différentes fonctions. (8 fonctions)
* On peut aussi retrouver des fonctions permettant d'afficher à l'écran des informations à l'utilisateur (ex. `showMainMenu()`ou `handleUserChoice()`)
* Et, on a aussi dans ce fichier des fonctions diverses facilitant la réalisation de certain spec (ex. `infoCapaciteMaximumSalle(nomSalle, listeCreneaux)`)

**`Parser.js`**
* Exporte un objet `parser` permettant de tranformer les fichier de donnée au format `.cru` en des objets utilisable par l'application.
* L'objet parser contient une méthode `parse()`, permettant d'effectuer l'opération.
* Le parseur utilise des structures d'objet JavaScript détaillés ci-dessous.

**`cours.js`**
* Détaille un cours une fois transformer en objet JavaScript.
* Un `cours` possède un UV (son identifiant) ainsi qu'une liste de `créneau`. 

**`creneauJ.js`**
* Détaille le créneau d'un cours, une fois transformer en objet JavaScript.
* On peut noter qu'un `créneau` possède un nom, un type, une capacité, des données sur la date (jour, heure début, heure de fin), un index et enfin une salle.

# III. Pistes d'évolutions à moyen terme <a name="3"/>

1. **Refonte de la structure de l'application** <br>
Séparer les différentes fonctionnalités dans différents modules. Ces modules seraient ensuite importer dans le main.js pour utiliser chacune de ces fonctionnalités en fonction du choix de l'utilisateur. Ces modifications permettrons d'avoir un code plus structuré et lisible. Il facilitera aussi la maintenance et la capacité de l'application de s'agrandir.
2. **Ajout de Commentaire Explicite** <br> 
Rajouter des commentaires plus explicite sur l'ensemble des fonctions, pour comprendre plus facilement quel est le rôle de chacune des fonctions.
3. **Nommage des Fonctions & Variable** <br>
Donner des noms en rapport avec le rôle d'une fonction/variable, dans l'objectif de plus facilement comprendre leur rôle. De plus, on retrouve certain nom en français, puis en anglais. Il est préférable d'écrire son code en anglais, pour prévoir la reprise du code par une équipe étrangère.