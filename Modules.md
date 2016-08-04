## Random ##

Just like it sounds, this module will pick moves and pokemon at complete random. It will not ever switch, unless it uses a switching move (like baton pass, or volt switch) or the current pokemon faints. That's about it. It's not very good.

Abbreviated: r

Default Format: randombattle

## Biased ##

In this mode, the bot will still pick moves randomly, however each moveslot has a weight to it. In the Pokemon Showdown editor, the move slots are numbered starting with 1 at the top, and 4 at the bottom. This mode also will only switch under the same conditions as Random.

The weights of each slot can be edited in botInfo.txt, where they can be any number between 0-1 inclusive. The total of all four weights should also be able to exceed 1, but this has not been tested extensively and may have unexpected results.

Abbreviated: b

Default Format: ou

## Analytic ##

This mode utilises an encyclopedia of moves and pokemon data to assess the current situation and act accordingly. The encyclopediae themselves are modified versions of files found in the [Pokemon Showdown!'s own source](https://github.com/Zarel/Pokemon-Showdown).

The thought flow of analytic mode is that the bot:

1. Checks if it's in a dangerous situation (bad type matchup) and switches if necessary.
2. Gauges the effectiveness of each move against the opponent's type, ability, its own STAB, etc.
3. Repeat

The mode is limited currently in the following ways (which will hopefully be expanded upon):

* It only picks the first pokemon in its team as the lead.
* It does not use non-damaging moves, or does not use them frequently or intelligently.
* May needlessly switch, sometimes cyclically.
* When selecting a move, it is offensively-minded. However when switching it only considers the defensive attributes of each choice.
* No gauge on the health of either pokemon.
* No support yet for the multitudes of extra data for each pokemon (items, stats, etc)

Abbreviation: a

Default format: ou