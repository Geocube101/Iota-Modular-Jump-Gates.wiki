# Jump Gate Explosions

Jump Gate explosions is a feature that causes a gate to explode from either receiving<br />
too much damage whilst active or from self destructing via the terminal menu or hotbar actions.<br />
*To enable gate explosions, see the "[EnableGateExplosions](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#enablegateexplosions)" configuration option.*

### Explosion Conditions:
* The ratio of disabled drives to working drives exceeds the set point during a jump
* The self destruct was triggered either via the action bar or terminal controls

***

*An explosion as seen from a far away gate: https://youtu.be/-sYGiBkIVHs*<br />
[![Jump Gate Ground Explosion](https://img.youtube.com/vi/-sYGiBkIVHs/0.jpg)](https://youtu.be/-sYGiBkIVHs)

Gate explosions depend on the size of the gate and the total stored power in<br />
the gate's drives. The more power or the larger the gate, the larger the explosion.

***

*An explosion as seen from Earth-Like: https://youtu.be/4C8A-6syFZI*<br />
[![Jump Gate Ground Explosion](https://img.youtube.com/vi/4C8A-6syFZI/0.jpg)](https://youtu.be/4C8A-6syFZI)

Explosions deal large amounts of damage to nearby grids and players, and applies a knockback<br />
force as well to non-static grids and players. The farther away a player or grid is from the<br />
epicenter, the less damage and knockback force is delivered. Even small gates can have their explosion<br />
force felt from dozens of kilometers away!

***

*An explosion as seen from a Nearby Asteroid: https://youtu.be/at9bMmjVJbg*<br />
[![Jump Gate Ground Explosion](https://img.youtube.com/vi/at9bMmjVJbg/0.jpg)](https://youtu.be/at9bMmjVJbg)

Gates only run the risk of exploding when the gate is active (i.e. actively charging for a jump).<br />
If the number of disabled drives reaches the percentage specified in the config, the gate will spontaneously<br />
explode. If there are already too many disabled drives before a jump is initiated, the gate will prevent<br />
the jump, citing damage to the structure.