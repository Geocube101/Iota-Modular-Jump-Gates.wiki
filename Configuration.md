The configuration file can be found in the world's local storage folder.
This page covers each of the options and what they do.
Most of the block specific options have an entry for both large and small grid variants. Those will be excluded here for simplicity

# Capacitor Configuration
***
## MaxCapacitorChargeMW
The maximum possible charge this capacitor can hold in megawatts

_Default:_ 1000 Large, 200 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [1,INF)

## MaxCapacitorChargeRateMW
The maximum possible rate of charge of this capacitor in megawatts per second

_Default:_ 12.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

## CapacitorChargeRateFalloff
The rate at which a capacitor's charge rate drops.<br />
This value controls the exponent "A" to the following equation: `R = (1 - C) ^ (1 / A)`<br />
Where:<br />
* R = The momentary rate of charge<br />
* C = The capacitor's charge percentage<br />
* A = How quickly this curve falls off (1 is linear)

_Default:_ 2.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)

## CapacitorChargeEfficiency
The power transfer efficiency of capacitors when charging

_Default:_ 0.95 Large, 0.8 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

## CapacitorDischargeEfficiency
The power transfer efficiency of capacitors when discharging

_Default:_ 0.75 Large, 0.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

# Drive Configuration
***
## DriveRaycastDistance
The maximum distance (in meters) a drive can raycast to check gate intersections

_Default:_ 250 Large, 50 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0, INF)

## DriveRaycastWidth
The maximum offset (in meters) in which rays are considered to be overlapping

_Default:_ 2.5 Large, 0.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0, INF)

## MaxDriveChargeMW
The maximum possible charge this drive can hold in megawatts

_Default:_ 100 Large, 25 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [1,INF)

## MaxDriveChargeRateMW
The maximum possible rate of charge of this drive in megawatts per second

_Default:_ 10 Large, 2 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

## DriveChargeRateFalloff
The rate at which a drive's charge rate drops.<br />
This value controls the exponent "A" to the following equation: `R = (1 - C) ^ (1 / A)`<br />
Where:<br />
* R = The momentary rate of charge<br />
* C = The drive's charge percentage<br />
* A = How quickly this curve falls off (1 is linear)

_Default:_ 2.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)

## DriveInputWattageMW
The base power draw of drives in megawatts

_Default:_ 100 Large, 25 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)