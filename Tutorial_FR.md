Le constructeur principal est :
JsonMessage msg = new JsonMessage(JsonPosition position); 

Vous avez 3 positions :

* CHAT (message cliquable)
* SYSTEM_MESSAGE (message cliquable)
* ACTION_BAR (message dans l'action bar)

Pour ajouter du texte, utilisez la fonction :
` msg.text(String message); `

Pour ajouter du texte et de la couleur, utilisez la fonction :
` msg.text(String message, JsonColor color); `

Vous avez plein de couleur disponible :

> BLACK , DARK_BLUE , DARK_GREEN , DARK_AQUA , DARK_RED , DARK_PURPLE , GOLD , GRAY , DARK_GRAY , BLUE , GREEN , AQUA , RED , LIGHT_PURPLE , YELLOW , WHITE

Pour ajouter du texte, couleur et un format; utilisez la fonction :
` msg.text(String message, JsonColor color, JsonFormat format); `
ou
` msg.text(String message, JsonColor color, JsonFormat[] formats); `
Pour utiliser plusieurs formats en même temps.


exemple : 
` msg.text("bonjour", JsonColor.YELLOW, new JsonFomat[] {JsonFormat.BOLD, JsonFormat.ITALIC}); `

Vous avez plusieurs formats :

> OBFUSCATED , BOLD , STRIKETHROUGH , UNDERLINE , ITALIC



Après, Pour utiliser l'extra texte ( fonctionne que avec les positions CHAT et ACTION_BAR ) , utilisez le constructeur :
` JsonExtra extra = new JsonExtra(les mêmes paramètres que la fonction text()); `


Pour ajouter un hover event (souris qui survol le texte), utilisez :
` extra.hover(JsonHoverEventType type, String value); `


Vous avez 1 type de hover event :

* SHOW_TEXT // Va afficher ' value ' quand la souris survolera l'extra texte. 

Pour ajouter un click event (clic sur le texte), utilisez  :
` extra.click(JsonClickEventType type, String value); `


Vous avez un type de click event :

* SUGGEST_COMMAND // Va insérer dans votre barre de saisie de texte ' value '
* RUN_COMMAND // Va exécuter  ' value '
* OPEN_URL // Va ouvrir ' value ' en tant que lien sur votre navigateur par défaut 

Ensuite, pour ajouter votre JsonExtra dans votre JsonMessage, utilisez :
` msg.extra(extra.work()); `


Pour envoyer le JsonMessage à un joueur , utilisez :
` msg.send(Player p); `


Pour envoyer le JsonMessage à tous les joueurs , utilisez  :
` msg.sendToAll(); `



Faite en bonne usage 