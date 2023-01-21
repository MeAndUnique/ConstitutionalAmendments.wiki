Support has been added for a handful of new effects:
* **MAXHP: n** - Adjusts the maximum hit points of the bearer by n, where can be any number.
* **SHAREDMG: n**, and **SHAREHEAL: n** - Any damage or healing, respectively, that is received by a creature with one of these effects will be shared with another creature, in proportion with n, where n can be any number.
* * When the effect is targeted, the target of the effect will receive the shared damage or healing.
* * Then the effect is not targeted, the applier of the effect will receive the shared damage or healing.
* **HD: x** - Adds x when the bearer of the effect rolls Hit Dice, where x can be dice and numbers.
* **HDMULT: n** - Causes the result of a hit die roll to be multiplied by n, where n is any number. Note: extra dice added by HD effects are not multiplied, but extra flat numbers are.

## Examples
* Aid Spell - `Aid; MAXHP: 5`
* Warding Bond - `Warding Bond; AC: 1; SAVE: 1; RESIST: all; SHAREDMG: 1`
* Song of Rest - `Song of Rest; HD: 1d6`
* Periapt of Wound Closure - `Periapt of Wound Closure: HDMULT: 2`