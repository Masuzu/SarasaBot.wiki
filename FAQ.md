# Frequently Asked Questions

Please note that Chrome 65.0.3325 is not compatible anymore. Please refer to the setup and installation [page](https://github.com/Masuzu/ZooeyBot/wiki/Setup-and-installation).

[How to stop Sarasa?](https://github.com/Masuzu/SarasaBot/wiki/FAQ#how-to-stop-sarasa)

[I get an unregistered user error message!](https://github.com/Masuzu/SarasaBot/wiki/FAQ#i-get-an-unregistered-user-error-message)

[Failed to detect the Twitter side menu](https://github.com/Masuzu/SarasaBot/wiki/FAQ#failed-to-detect-the-twitter-side-menu)

[How can I configure Sarasa?](https://github.com/Masuzu/SarasaBot/wiki/FAQ#how-can-i-configure-sarasa)

[No active window with Granblue Fantasy was found!](https://github.com/Masuzu/SarasaBot/wiki/FAQ#no-active-window-with-grandblue-fantasy-was-found)

[Using non-ANSI characters in the configuration file and Lua scripts cause Zooey to crash!](https://github.com/Masuzu/ZooeyBot/wiki/FAQ#using-non-ansi-characters-in-the-configuration-file-and-lua-scripts-cause-zooey-to-crash)

[Invalid Twitter credentials](https://github.com/Masuzu/SarasaBot/wiki/FAQ#invalid-twitter-credentials)

[Nothing happens after navigating to the quest menu!](https://github.com/Masuzu/SarasaBot/wiki/FAQ#nothing-happens-after-navigating-to-the-quest-menu)

[Sarasa keeps reloading the same page over and over!](https://github.com/Masuzu/SarasaBot/wiki/FAQ#sarasa-keeps-reloading-the-same-page-over-and-over)

[How to make Sarasa use skills and summons during combat?](https://github.com/Masuzu/SarasaBot/wiki/FAQ#how-to-make-sarasa-use-skills-and-summons-during-combat)

[Sarasa can't use skills due to the skill description popup!](https://github.com/Masuzu/SarasaBot/wiki/FAQ#sarasa-cant-use-skills-due-to-the-skill-description-popup)

[Sarasa is not using skills or summons but my Lua scripts are valid! (Viramate user)](https://github.com/Masuzu/SarasaBot/wiki/FAQ#sarasa-is-not-using-skills-or-summons-but-my-lua-scripts-are-valid-viramate-user)

[I am getting a lot of "No response received after an abnormally long time" messages](https://github.com/Masuzu/SarasaBot/wiki/FAQ#i-am-getting-a-lot-of-no-response-received-after-an-abnormally-long-time-messages)

[Sarasa is stuck at the party selection screen (low screen resolution)](https://github.com/Masuzu/SarasaBot/wiki/FAQ#sarasa-is-getting-stuck-at-the-summon-selection-page-low-screen-resolution-scenario)

[Paused in debugger](https://github.com/Masuzu/SarasaBot/wiki/FAQ#paused-in-debugger)

[Why Viramate or (insert here any other extension name which can be found on the Chrome store) can be easily detected?](https://github.com/Masuzu/SarasaBot/wiki/FAQ#why-viramate-or-insert-here-any-other-extension-name-which-can-be-found-on-the-chrome-store-can-be-easily-detected)

[Why tampering with frame per seconds and other similar hacks can be easily detected?](https://github.com/Masuzu/SarasaBot/wiki/FAQ#why-tampering-with-frame-per-seconds-and-other-similar-hacks-can-be-easily-detected)

## How to stop Sarasa?

Press F1 to stop Sarasa. This defaut hotkey can be configured in the file `SarasaBot.ini` by overriding the parameter `ExitKeyCode`.

Sarasa will stop automatically after `TimeLimitInSeconds` milliseconds are elapsed (if Sarasa is in a battle when the timer is triggered, Sarasa will first complete the battle before stopping), or after `MaxNumSoulBerries` or `MaxNumSoulBalms` are consumed. Sarasa will also detect when the captcha screen appears and stop.

## I get an unregistered user error message!

When you run Sarasa Bot, a text file `serial_number.txt` will be created in the same folder as the executable file. Please make sure that its contents matches the serial number on your [management page](https://poker-bot.azurewebsites.net/SarasaBot/en/Manage). If it does not, update your serial number on [this page](https://poker-bot.azurewebsites.net/en/Manage/ChangeSerialNumber).

## Failed to detect the Twitter side menu

During the calibration phase, you may encounter this error: ![](https://i.imgur.com/WIaxNhJ.png)

Simply refresh your page to complete the calibration phase.

## How can I configure Sarasa?

All the user-defined configuration parameters of Sarasa can be found in the configuration file `SarasaBot.ini`. All you need is a text editor to open and edit this file.

## No active window with Grandblue Fantasy was found!

Check that the `language` setting under the `General` section of the configuration file `SarasaBot.ini` matches the in-game settings you use.

## Using non-ANSI characters in the configuration file and Lua scripts cause Zooey to crash!

Please make sure to encode your files using UTF8 as shown below (using Notepad++)
![](https://i.imgur.com/LQ9YCZw.png)

## Invalid Twitter credentials

Please double check that you copied the correct Twitter credentials in the `Twitter` section of the `SarasaBot.ini` file. To do so, please refer to the [installation guide](https://github.com/Masuzu/SarasaBot/wiki/Setup-and-installation#obtaining-twitter-credentials-for-sarasa-bot). Then, make sure that you saved `SarasaBot.ini` using UTF8 (refer to the section right above ^).

If you still get the same error message after switching to UTF8, consider using UTF8 encoding without BOM instead:

![image](https://user-images.githubusercontent.com/5464705/33544704-1549cc68-d8dc-11e7-9cde-df54e3a15dbe.png)

## Nothing happens after navigating to the quest menu!

Please check your in-game scaling settings and Chrome browser zoom (it should be set to 100%).
Refer to https://github.com/Masuzu/ZooeyBot/wiki/FAQ#i-have-scaling-issues-again for more details.

## Sarasa keeps reloading the same page over and over!

Please refer to [this issue](https://github.com/Masuzu/ZooeyBot/issues/421) and the solution proposed in the end (modification of the Chrome search bar autocompletion settings).

## I do not want Sarasa to skip animations!

Simply edit the configuration file `SarasaBot.ini` and set the configuration parameter `ReloadPageOnLastBattle` to false.

## How to make Sarasa use skills and summons during combat?

By default, skill and summon usage is disabled. To enable it, edit the configuration file `SarasaBot.ini` and update the parameter `LuaScript` under the `Combat` section to path of the Lua script to use. If you provide an invalid path, the script will be ignored and Sarasa will continue to use regular attacks only.

If you script contains a syntax error, Sarasa will display an error message with the line in the script and the reason for the error.

Please read the [scripting guide](https://github.com/Masuzu/SarasaBot/wiki/Lua-scripts) for more details.

## Sarasa can't use skills due to the skill description popup!

Please toggle off the skill description menu as mentioned [here](https://github.com/Masuzu/ZooeyBot/issues/672).

## Sarasa is not using skills or summons but my Lua scripts are valid! (Viramate user)

Make sure that you set to true to configuration parameter `UseViramate` in the `ZooeyBot.ini` file.

Please make sure that you enabled skill and summon shortcuts in the Viramate options as shown below:
![](https://i.imgur.com/KOtV35A.png)

## I am getting a lot of "No response received after an abnormally long time" messages

Please increase the values for the delays following an attack and/or ability use and/or summon use. You will find those parameters under the `Combat` section: `MinWaitTimeInMsAfterAttack`, `MinWaitTimeInMsAfterSummon` and `MinWaitTimeInMsAfterAbility`. Values are given in milliseconds.

##  Sarasa is getting stuck at the summon selection page (low screen resolution scenario)

Please refer to the working solution suggested [here](https://github.com/Masuzu/ZooeyBot/issues/117). Another more convenient option is to toggle to Chrome full screen mode before navigating to the quest menu, as mentioned [here](https://github.com/Masuzu/SarasaBot/issues/101).

## Paused in debugger

Please refer to [this](https://github.com/Masuzu/SarasaBot/issues/138) issue for more details on how to stop receiving this Chrome Devtools error message.

## Why Viramate or (insert here any other extension name which can be found on the Chrome store) can be easily detected?

By design from Google, the only way to know whether a Chrome extension is used is to know its ID. As stated above, Chrome Web Store extensions have a fixed ID from the first day they are released on the store. Sarasa is not available on the Chrome Web Store and is installed by loading it manually. Therefore, having a floating ID different for each user and which can be changed [at any time](https://github.com/Masuzu/SarasaBot/wiki/Regenerating-your-Sarasa-extension-ID) makes it untrackable.

## Why tampering with frame per seconds and other similar hacks can be easily detected?

Just to give you some context, this allowed players to increase the speed of the animations by a significant amount, resulting in faster turns and thus much more damage dealt than regular players. This was achieved by *modifying* some of the Javascript variables on the GBF webpage. Detecting that a variable has an impossible value in your webpage is easy, isn't it? Bingo!

**Sarasa does not mess with any of the elements of the HTML page, neither does it try to modify any of the Javascript variables on the GBF webpage.**