## L’idée : 
* Se mettre d’accord sur une série ou un film à regarder
* Cartes à swiper à droite ou à gauche style Tinder (meilleur mécanisme ?)
* Pour créer une session : Un créateur possède un code qu’il diffuse à ses amis. Les autres participants entrent le code pour rejoindre la session
* Deep link : Création d’un lien automatiquement par le créateur de session qu’il diffuse à ses amis. Les autres participants entrent dans la session en cliquant sur le lien
* Tri par plateforme 
* Tri par genre
* Proposition de film affinée en fonction de la popularité des films
* Avoir un mécanisme qui permet d’affiner les suggestions pour le groupe d’utilisateur en fonction des choix de chacun
* Blacklist une suggestion
* Plusieurs styles de sessions : Tout le monde d’accord / Majorité


## Questions :
* API des plus grandes plateformes (Netflix, Amazon, Canal+) disponibles ?
* API Sens critique ?
* API imdb ?
* La session doit-elle être éphémère ? Ou peut on garder en mémoire les swipes passés afin de se baser dessus pour une session future ?


## MOTO : 
Simplicité (UX principalement)

## Stack :
* Progressive Web App (React.js) ? Hello world Ronan
* Hosting Firebase ? Feedback Ronan
* Autre solution d’hosting ? Feedback Thomas
* React-native ? Hello world Tristan
* NativeScript ?
* Flutter ?  Hello world Thomas

## Données :
* Films (et toutes les metadata)
* Session 
* Utilisateur
* Choix d’utilisateur

SQL ou NOSQL ? Neo4J pour la suggestion de film ?

GRAPHQL ?

## MVP :
* Un utilisateur peut créer une session
* Un utilisateur peut partager une session créée
* Un utilisateur peut rejoindre une session créée
* Un utilisateur doit choisir un pseudonyme lorsqu’il entre dans une session
* Un utilisateur voit une carte qui contient le titre + cover d’un film faisant parti du top 100 imdb (ou autre, à définir plus tard) lorsqu’il est dans une session 
* Un utilisateur peut “swiper” la carte à gauche (non) ou à droite (oui) 
* Un utilisateur voit apparaître une nouvelle carte après un “swipe”
* Tous utilisateurs voient apparaître une carte indiquant qu’il y a eu match avec la majorité du groupe
* Un utilisateur peut quitter la session une fois qu’il y a eu match
