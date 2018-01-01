**Creating Icons**
* To create an icon I use [elgato's icon creator](https://www.elgato.com/gaming/keycreator).

**Setting Icon For Function**
1) Create your icon and save it to your computer.
2) Rename the icon you just created to match the name of the function.  This way the application knows which icon goes with which function.
3) Move your icon into the correct folder in the Images folder.  Default location: C:\Program Files (x86)\SCRIBE StreamDeck\Images

_Here is an example:_
* Function in the xml document: `<function name="IFNULL" value="IF(ISNULLOREMPTY(),NULL,)"/>`.
* Icon name needs to be "IFNULL" (without quotes).  
* This function is in the `<UserDefined>` section of the xml so the icon needs to go in the "UserDefined" folder in the images folder.