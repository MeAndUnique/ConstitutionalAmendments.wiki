Support has been added for six new special damage types:

* max*: The target's maximum hit points are reduced by the damage dealt.
* steal*: The attacker is healed for the damage dealt to the target.
* hsteal: The attacker is healed for half of the damage dealt to the target.
* stealtemp*: The attacker is gains temporary hit points equivalent to the damage dealt.
* hstealtemp: The attacker is gains temporary hit points equivalent to half of the damage dealt.
* transfer*: The damage is dealt to the attacker and the target is healed by the damage taken.

*If one of these damage types is followed by a 'n' damage type, where n is any positive number, the secondary effect is scaled by n. E.g. steal, '0.5' is identical to hsteal.

For example a vampire's bite can be fully automated by updating the damage entry to the following: [DMG: 1d6+4 piercing + 3d6 necrotic, max, steal]. And the Life Transference spell can be automated using: 4d6 necrotic, transfer, '2'.