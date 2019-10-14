Use Sarasa bot's train mode to have Sarasa go on auto-pilot mode in co-op rooms with repeating quest settings.

Note that rooms with player ready checks are not supported, but who goes into those rooms anyways? You do not need to apply for a Twitter account either to use the Sarasa's Train Mode.

![](https://i.imgur.com/bLSzzKQ.png)

To enable this mode, start by updating your `SarasaBot.ini` configuration file by editing the `TrainMode` section:

```
[TrainMode]
# Make sure to set this settings to true
Enabled=true
# The amount of BP required to start the raid set in the co-op room. Make sure to update this according to the raid you are going to join.
RaidBattlePointCost=2 
```

Start Sarasa