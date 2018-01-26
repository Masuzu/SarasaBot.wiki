## User-defined preferred summons

You can force Sarasa to select summons among a list of preferences before starting each battle, and force a summon list reset if your favourite summon(s) could not be found. This list of preferences is configured by the parameter `PreferredSummons` under the `Summon` section.

It is also possible to require a specific "bless rank" for preferred summons. For instance, you can choose to select only *maximum limit break* or *final limit break* Bahamut summons by typing `Bahamut_1` in your list of preferred summons. If the "bless rank" is not specified (`Bahamut` for instance), then Bahamut summons of any level will be selected. To select only *final limit break* Bahamut summons, type in `Bahamut_2` in your list of preferred summons.
 
The syntax is `(summon name)_(bless rank)`.
"Bless rank" 0 (or unspecified) will select any summon matching `summon name`.
"Bless rank" 1 will select any summon matching `summon name` which is *maximum limit break* or *final limit break*.
"Bless rank" 2 will select any summon matching `summon name` which is *final limit break*.

## Miscellaneous

Make sure to set the parameter `RerollSummonWhenNoPreferredSummonWasFound` to true to force summon rerolling.

To always force the selection of the first summon in the summon selection screen without having to scroll down, leave `PreferredSummons` blank or set an unexisting summon name (`PreferredSummons=foo_bar` for instance) **and** set `RerollSummonWhenNoPreferredSummonWasFound` to `false`.

If you use Viramate, you can somehow control the order in which the summons appear in your support summon list. More information [here](https://github.com/Masuzu/SarasaBot/issues/9).

You can have the same summon appear multiple times but with different bless ranks, such as `Bahamut_2,Hades_1,Bahamut_1` for instance. If no *final limit break* Bahamut is available, then *maximum limit break* Hades will be chosen. If no *final limit break* Bahamut and no *maximum limit break* Hades are available, then any *maximum limit break* Bahamut will be chosen, if possible.