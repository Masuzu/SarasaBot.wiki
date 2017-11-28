# Lua scripts

By default, after joining a raid, Sarasa will perform regular attacks each turn until the raid is cleared or your party falls. Lua scripts are used by Sarasa to let you customize the combat behaviour.

## [Examples](https://github.com/Masuzu/ZooeyBot/tree/master/Scripts)

## Writing scripts

If you are already familiar with Zooey bot, the set of Lua script commands available with Sarasa bot is the same as with Zooey Bot. Refer to **[this page](https://github.com/Masuzu/ZooeyBot/wiki/Lua-scripts)** for details.

Sarasa adds another special command `TerminateBattle()` which ends any subsequent action in the currently joined raid and forces Sarasa to:
- look for another raid to join (if there are less than 3 ongoing battles)
- check whether some battles ended and collect the loot otherwise