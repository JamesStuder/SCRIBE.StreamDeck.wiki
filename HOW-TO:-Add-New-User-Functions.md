To create a new user function do perform the following steps:

1) Open SCRIBE.Functions.xml.  Default location is C:\Program Files (x86)\SCRIBE StreamDeck\Data.
2) At the top you will `<UserDefined>` section.
3) Add a new function between `<UserDefined> </UserDefined>`.  Here is a template to use: `<function name="CHANGEME" value="CHANGEME"/>`.
    * "name" is how you will refer to the function.  This is extremely important when creating a new icon.
    * "value" is what will be placed at the cursor when you release the button on the Stream Deck.
4) Save the updated XML.
5) The final step is creating and setting an icon for the new function.  Please check the "Creating Icons" section in the ["Update Icons"](https://github.com/medicstuder/SCRIBE.StreamDeck/wiki/HOW-TO:-Update-Icons) page."