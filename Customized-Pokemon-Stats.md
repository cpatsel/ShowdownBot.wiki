Normally, the bot uses a (fairly simple) algorithm to classify which Pokemon perform what roles (physically offensive, specially defensive, etc). Obviously this has some flaws, so to help offset this, certain Pokemon can be manually classified and given specific stat distributions.

### roleOverride.js

In the data folder, there is a file called roleOverride.js. Within this file, you can set the specifics for any particular Pokemon. Take a look at the Suicune definition:

    "suicune":{name:"suicune",role:{setup:true,tank:true},deftype:{physical:true}},

The first "suicune" is simply the identifier. For clarity's sake, it's recommended to keep this the same.

**name**: This must be the name of the pokemon as it appears in pokedex.js.

**role**: This is an object which can have the following values set for true: lead, physical, special, mixed, tank.
  In addition, it can also have the setup flag, which indicates that this Pokemon should attempt to boost before attacking.

**deftype**: This is an object which can have the following values: physical, special, mixed, any

**Stat Spreads and Items**: See the section below.

It is worth noting that Pokemon defined this way will apply for both your and your opponent's Pokemon.

### Personal Pokemon
Personal Pokemon is a term I use to refer to Pokemon on your own team. These count as a separate entry than the Pokemon presumed by the bot to be used by its opponents.

     "magcargo":{name:"magcargo",item:"airballoon",personal:true,statspread:{spaEV:252,speEV:252}}

As seen from the example, a personal pokemon is defined with the personal:true flag.

Since there is no real way as of yet to determine what items a Pokemon has, it would be in yours and the bot's best interest to define what items its team members have. Do note however, that currently only some items such as choice items and life orb are supported.

Stat spreads, that is, the Pokemon's EV's, IV's and nature are automatically determined as mentioned above. However, since your own team is likely to differ from this spread, you can define what evs and ivs it has with the statspread object. To alter the EVs of the special attack stat, use spaEV: x; to alter the attack IVs, use atkIV, and so on. IVs default to a value of 31, whereas EVs default to a value of 0. It will accept nonsensical values, but may have unknown consequences.

Natures are defined like so: For a +atk, -spd nature, it would be represented by statspread {atkNatureMod:1.1,spdNatureMod:0.9}