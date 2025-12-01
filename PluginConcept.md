QU'EST QUI EST PRÉVU POUR STARDIUMDUNGEONS :

Le joueur est toujours envoyé au spawn lors de sa connexion au serveur
Il effectue ensuite une commande /dungeon join <INSTANCE_NAME> ou la console exécute la commande /dungeon invite <INSTANCE_NAME>

Différentes classes dans le plugin:

Le InstanceManager gère les différentes instances de donjons. Il s'occupe de garder une hashmap des différentes parties en cours sur le serveur. Les différentes parties sont enregistré comme instance dans le
système et chaque serveur peut rouler 10 instances en même temps. La classe s'occupe d'enregistrer le statut de l'instance dans un placeholder et lorsque l'instance est en available les joueurs peuvent
rejoindre l'instance pour rejoindre. Si on rejoin une nouvelle instance ça quitte automatiquement l'ancienne instance.

Ensuite chaque instance peut être configuré avec les paramètres suivant:

-MINIMUM_PLAYER: 3 #Le nombre minimum de joueur pour débuter la partie 
-SPAWN_POINT_LOCATION #Défini la localisation du point de spawn des joueurs 
-Ensuite d'une façon ou d'une autre des conditions doivent être rempli pour que le Boss spawn dans le donjon
-STATUS: IN_PROGRESS / READY / DISABLED

Aussi, la classe PlayerManager garde un tracking de quel joueur est dans quel instance et permet donc au plugin d'envoyer périodiquement des messages au joueur en attente de rejoindre un donjon
Il détecte aussi si les joueurs se déconnecte et les enlève alors de l'instance. Il ne pourront pas rejoindre si ils se déconnecte et son TP au spawn à chaque connexion.

Le plugin conserve en YAML le statut de l'instance et l'enregistre. L'InstanceManager vérifiera qu'il ya encore des joueurs dans la partie et si aucun joueur présent il close la partie.

La classe PlayerManager empêche le joueur de toute commande sauf la commande /dungeon leave pour quitter le donjon actuel et être retéléporté au Spawn des Donjons 

Le instance manager peut aussi adapté les différent spawn de mob en fonction du nombre de joueur présent
