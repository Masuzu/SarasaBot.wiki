# Repeating quests automation

Use Sarasa bot's train mode to have Sarasa go on auto-pilot mode in co-op rooms with repeating quest settings.

![](https://i.imgur.com/bLSzzKQ.png)

## Setup instructions

To enable this mode, start by updating your `SarasaBot.ini` configuration file by editing the `TrainMode` section:

```
[TrainMode]
# Make sure to set this settings to true
Enabled=true
# The amount of BP required to start the raid set in the co-op room. Make sure to update this according to the raid you are going to join.
RaidBattlePointCost=2 
```

Start `Sarasa.exe` and navigate to the co-op raid lobby. If you are the first player to host the raid, make sure to wait for the room to be filled before starting! Once you selected your support summon and are ready to start, start the Sarasa Bot extension, as described in the [Getting started guide](https://github.com/Masuzu/SarasaBot/wiki/Getting-started), section 7, and Sarasa will take over!

## Remarks

Rooms with player ready checks are not supported, but who goes into those rooms anyways? You do not need to apply for a Twitter account either to use the Sarasa's Train Mode.