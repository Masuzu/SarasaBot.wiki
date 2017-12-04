Before you start Sarasa bot, you will need to edit the configuration file `SarasaBot.ini` and update some configuration parameters.

1. Set the configuration parameter `Language` under the `General` section to `en` or `jp` to match the language setting you use for Granblue Fantasy.

2. Define the list of raids to filter and join. Please refer to the [Raid selection](https://github.com/Masuzu/SarasaBot/wiki/Raid-selection) documentation for more details.

3. Change the default preferred summons to use. If you use the Japanese version of the game, names have to be given in Japanese. More information about summon selection can be found [here](https://github.com/Masuzu/SarasaBot/wiki/Summon-selection)

4. The default Lua script `Scripts/one_punch.lua` (defined by the parameter `LuaScript` under the `Combat` section) will: have the main character cast the first skill then stop the battle and look for another raid to join. A comprehensive documentation about the Lua script features available for Sarasa Bot can be found [here](https://github.com/Masuzu/SarasaBot/wiki/Lua-scripts).

5. Press F12 to display the Chrome DevTools window. Make sure to select the Network tab as shown below:

![](https://i.imgur.com/DRCx90G.png)

Depending on whether your have the DevTools window docked at the bottom or on the right side, set the parameter `ChromeDevToolsWindowDockedOnTheRight` to `false` (if docked at the bottom) or to `true` otherwise (this parameter can be found under the `General` section of `SarasaBot.ini`).

6.  **Make sure that there is at least one raid that can be joined** before you start Sarasa, which means: strictly less than 5 unclaimed raids and stricly less than 3 ongoing raids. Run `SarasaBot.exe`. You will start seeing raid codes listed in the console after a short while, green ones being potential raids to join.

7. Start the Sarasa Bot extension:

![](https://i.imgur.com/Es5Ks9X.png)

8. When the message telling to navigate to the Quest menu is displayed, do so. This will trigger the initialization phase of Sarasa and from this point, Sarasa will take on and start punching raids for you! Please refer to [this page](https://github.com/Masuzu/SarasaBot/wiki/Lua-scripts) if you would like to customize further the combat behaviour of Sarasa.

May lady luck be with you!

Final note: each time you run SarasaBot.exe, a text file `raid_list.txt` will be created/overwritten. It lists all the raids tracked during your farming session and the number of times a given raid was "published".