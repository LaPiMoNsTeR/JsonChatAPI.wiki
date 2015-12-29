### JsonMessage
The principal construction is :<br/>
` JsonMessage msg = new JsonMessage(JsonPosition position); `
<br/><br/>
You have 3 positions :
* CHAT (clickable message)
* SYSTEM_MESSAGE (clickable message)
* ACTION_BAR (action bar message)

<br/>
To add text, you need use this function :<br/>
` msg.text(String message); `
<br/><br/>
To add text and color, you need use this function :<br/>
` msg.text(String message, JsonColor color); `
<br/><br/>
You have lot of color :<br/>
> BLACK , DARK_BLUE , DARK_GREEN , DARK_AQUA , DARK_RED , DARK_PURPLE , GOLD , GRAY , DARK_GRAY , BLUE , GREEN , AQUA , RED , LIGHT_PURPLE , YELLOW , WHITE

<br/>
To add text, color and format; you need use this function :<br/>
`msg.text(String message, JsonColor color, JsonFormat format);`<br/>
or<br/>
`msg.text(String message, JsonColor color, JsonFormat[] formats);`<br/>
To make table.
<br/><br/>

exemple : <br/>
`msg.text("welcome", JsonColor.YELLOW, new JsonFomat[] {JsonFormat.BOLD, JsonFormat.ITALIC});`



You have lot of format :<br/>
> OBFUSCATED , BOLD , STRIKETHROUGH , UNDERLINE , ITALIC

<br/>
<br/>

After, to use extra text ( just work with CHAT and SYSTEM_MESSAGE position ) , you need use :<br/>
` JsonExtra extra = new JsonExtra(same parameters as text); `
<br/><br/>

To add hover event (mouse hover), use :<br/>
` extra.hover(JsonHoverEventType type, String value); `
<br/><br/>

You have 1 JsonHoverEventType :
* SHOW_TEXT    // Will show ' value ' when mouse hover text in extra.
<br/><br/>

To add click event (mouse click), use :<br/>
` extra.click(JsonClickEventType type, String value); `
<br/><br/>

You have 3 JsonClickEventType :
* SUGGEST_COMMAND    // Will print ' value ' in text entry bar
* RUN_COMMAND    // Will execute ' value '
* OPEN_URL    // Will open url ( value )
<br/><br/>

After, to add JsonExtra in your JsonMessage, use :<br/>
`msg.extra(extra.work());`
<br/><br/>

To send JsonMessage to player , use :<br/>
` msg.send(Player p); `
<br/><br/>

To send JsonMessage to all players, use :<br/>
` msg.sendToAll(); `
<br/><br/><br/>

### JsonTitle
The principal construction is :<br/>
` JsonTitle title = new JsonTitle(String title); `<br/>
and<br/>
` JsonTitle title = new JsonTitle(String title, String subtitle); `<br/>
<br/><br/>
To send JsonTitle to player , use :<br/>
` title.send(Player p); `
<br/><br/>

To send JsonTitle to all players, use :<br/>
` title.sendToAll(); `