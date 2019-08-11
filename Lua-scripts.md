# Lua scripts

Lua scripts are used by Sarasa to let you customize the combat behaviour. By default, after joining a raid, Sarasa will use the main character's first skill then stop the battle and look for another raid to join.

## [Examples](https://github.com/Masuzu/ZooeyBot/tree/master/Scripts)

## Writing scripts

If you are already familiar with Zooey bot, the set of Lua script commands available with Sarasa bot is the same as with Zooey Bot. Refer to **[this page](https://github.com/Masuzu/ZooeyBot/wiki/Lua-scripts)** for details.

Sarasa adds another special command `TerminateBattle()` which ends any subsequent action in the currently joined raid and forces Sarasa to:
- look for another raid to join (if there are less than 3 ongoing battles)
- check whether some battles ended and collect the loot otherwise

In a similar fashion, the special command `TerminateBattleAfterAttack()` will make Sarasa look for other raids to join after performing an attack. However, contrary to `TerminateBattle()`, it will not end the other actions scripted before the call to `TerminateBattleAfterAttack()`.

## Other specific commands to Sarasa Bot

Other players in the raids you join may perform attacks when you are not. However, the commands `enemy_1.hp` and `enemy_1.hp_percentage` will always return the same values until you perform yourself an action (casting an ability, using a summon or attacking). To work around this limitation, the commands  `enemy_1.GetHp()` and `enemy_1.GetHpPercentage()` allows to obtain the actual current HP of an enemy. (Change `enemy_1` to `enemy_2` or `enemy_3` depending on the target you are focusing on!)

## Loading different scripts depending on the current raid

Assuming that `shiva.lua` is a script located in the `Scripts` folder defined as following:
```
local shiva_module = {}
function shiva_module.DoActions(turn, battle)
  -- Do something meaningful
end

return shiva_module
```
You can load it from your main script by using the following syntax:
```
-- Make sure to omit the .lua extension and to use dots (.) and not slashes (/ or \)!
local shiva = require("Script.shiva")
shiva.DoActions(turn, battle)
```
where DoActions is the same method defined in the script `shiva.lua`.

You can then combine it using the enemy name, for instance:
```
if enemy_1.name == "XXX" then
  local XXX = require("Scripts.XXX")
  XXX.DoActions(turn, battle)
else if enemy_1.name == "YYY" then
  local YYY = require("Scripts.YYY")
  YYY.DoActions(turn, battle)
  end
end
```
If you have issues with the script loading part, you can simply copy and paste the contents of your script for a given raid in the corresponding `if enemy_1.name == ...` block. Please note that enemy names are localized: make sure you use the English or Japanese name depending on your language settings.