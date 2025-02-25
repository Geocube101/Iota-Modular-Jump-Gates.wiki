The configuration file can be found in the world's local storage folder.
This page covers each of the options and what they do.
Most of the block specific options have an entry for both large and small grid variants. Those will be excluded here for simplicity

# Capacitor Configuration
***
## MaxCapacitorChargeMW
The maximum possible charge this capacitor can hold in megawatts

_Default:_ 1000 Large, 200 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [1,INF)<br />

## MaxCapacitorChargeRateMW
The maximum possible rate of charge of this capacitor in megawatts per second

_Default:_ 12.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)<br />

## CapacitorChargeRateFalloff
The rate at which a large grid capacitor's charge rate drops.<br />
This value controls the exponent "A" to the following equation: `R = (1 - C) ^ (1 / A)`<br />
Where:<br />
* R = The momentary rate of charge<br />
* C = The capacitor's charge percentage<br />
* A = How quickly this curve falls off (1 is linear)

_Default:_ 2.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)<br />

## CapacitorChargeEfficiency
The power transfer efficiency of large grid capacitors when charging

_Default:_ 0.95 Large, 0.8 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]<br />