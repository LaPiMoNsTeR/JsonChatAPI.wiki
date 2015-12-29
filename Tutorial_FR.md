Le constructeur principal est :<br/>
` JsonMessage msg = new JsonMessage(JsonPosition position); `
<br/><br/>
Vous avez 3 positions :
* CHAT (message cliquable)
* SYSTEM_MESSAGE (message cliquable)
* ACTION_BAR (message dans l'action bar)

<br/>
Pour ajouter du texte, utilisez la fonction :<br/>
` msg.text(String message); `
<br/><br/>
Pour ajouter du texte et de la couleur, utilisez la fonction :<br/>
` msg.text(String message, JsonColor color); `
<br/><br/>
Vous avez plein de couleur disponible :<br/>
> BLACK , DARK_BLUE , DARK_GREEN , DARK_AQUA , DARK_RED , DARK_PURPLE , GOLD , GRAY , DARK_GRAY , BLUE , GREEN , AQUA , RED , LIGHT_PURPLE , YELLOW , WHITE

<br/>
Pour ajouter du texte, couleur et un format; utilisez la fonction :<br/>
` msg.text(String message, JsonColor color, JsonFormat format); `
ou<br/>
` msg.text(String message, JsonColor color, JsonFormat[] formats); `
Pour utiliser plusieurs formats en même temps.
<br/><br/>

exemple : <br/>
` msg.text("bonjour", JsonColor.YELLOW, new JsonFomat[] {JsonFormat.BOLD, JsonFormat.ITALIC}); `

Vous avez plusieurs formats :<br/>
> OBFUSCATED , BOLD , STRIKETHROUGH , UNDERLINE , ITALIC

<br/>
<br/>

Après, Pour utiliser l'extra texte ( fonctionne que avec les positions CHAT et ACTION_BAR ) , utilisez le constructeur :
` JsonExtra extra = new JsonExtra(les mêmes paramètres que la fonction text()); `
<br/><br/>

Pour ajouter un hover event (souris qui survol le texte), utilisez :<br/>
` extra.hover(JsonHoverEventType type, String value); `


Vous avez 1 type de hover event :
* SHOW_TEXT // Va afficher ' value ' quand la souris survolera l'extra texte. 
<br/><br/>

Pour ajouter un click event (clic sur le texte), utilisez :<br/>
` extra.click(JsonClickEventType type, String value); `
<br/><br/>

Vous avez un type de click event :
* SUGGEST_COMMAND // Va insérer dans votre barre de saisie de texte ' value '
* RUN_COMMAND // Va exécuter  ' value '
* OPEN_URL // Va ouvrir ' value ' en tant que lien sur votre navigateur par défaut 
<br/><br/>

Ensuite, pour ajouter votre JsonExtra dans votre JsonMessage, utilisez :<br/>
` msg.extra(extra.work()); `
<br/><br/>

Pour envoyer le JsonMessage à un joueur , utilisez :<br/>
` msg.send(Player p); `
<br/><br/>

Pour envoyer le JsonMessage à tous les joueurs , utilisez  :<br/>
` msg.sendToAll(); `
<br/><br/><br/>

### JsonTitle
Les constructeurs principaux sont :<br/>
` JsonTitle title = new JsonTitle(String title); `<br/>
et<br/>
` JsonTitle title = new JsonTitle(String title, String subtitle); `<br/>
<br/><br/>
Pour envoyer le JsonTitle à un joueur :<br/>
` title.send(Player p); `
<br/><br/>

Pour envoyer le JsonTitle à tout les joueurs :<br/>
` title.sendToAll(); `