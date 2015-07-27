# JsonChatAPI
JsonChatAPI is used for ease utilization of IChatBaseComponent. With this API, you can create a message in action bar or a clickable message.

## Tutorial
The principal construction is :
` JsonMessage msg = new JsonMessage(JsonPosition position); `

You have 3 positions :
* CHAT (clickable message)
* SYSTEM_MESSAGE (clickable message)
* ACTION_BAR (action bar message)

To add text, you need use this fonction :
` msg.text(String message); `

To add text and color, you need use this fonction :
` msg.text(String message, JsonColor color); `

You have lot of color :
> BLACK , DARK_BLUE , DARK_GREEN , DARK_AQUA , DARK_RED , DARK_PURPLE , GOLD , GRAY , DARK_GRAY , BLUE , GREEN , AQUA , RED , LIGHT_PURPLE , YELLOW , WHITE


To add text, color and format; you need use this fonction :

`msg.text(String message, JsonColor color, JsonFormat format);`

or

`msg.text(String message, JsonColor color, JsonFormat[] formats);`

To make table.


exemple : 
`msg.text("welcome", JsonColor.YELLOW, new JsonFomat[] {JsonFormat.BOLD, JsonFormat.<</code>>ITALIC});`




You have lot of format :
> OBFUSCATED , BOLD , STRIKETHROUGH , UNDERLINE , ITALIC

<br/>
<br/>

After, to use extra text ( just work with CHAT and SYSTEM_MESSAGE position ) , you need use this :

` JsonExtra extra = new JsonExtra(same parameters as text); `

<br/>

To add hover event (mouse hover), use this :
` extra.hover(JsonHoverEventType type, String value); `

<br/>

You have 1 JsonHoverEventType :
* SHOW_TEXT    // Will show ' value ' when mouse hover text in extra.
<br/>

To add click event (mouse click), use this :
` extra.click(JsonClickEventType type, String value); `
<br/>

You have 3 JsonClickEventType  :
* SUGGEST_COMMAND    // Will print ' value ' in text entry bar
* RUN_COMMAND    // Will execute ' value '
* OPEN_URL    // Will open url ( value )
<br/>

After, to add JsonExtra in your JsonMessage, use this :
`msg.extra(extra.work());`
<br/>

To send JsonMessage to player , use this :
` msg.send(Player p); `
<br/>

To send JsonMessage to all players, use this :
` msg.sendToAll(); `


### Make good use