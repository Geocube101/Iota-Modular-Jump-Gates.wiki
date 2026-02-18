![A Jump Gate Capacitor](https://github.com/Geocube101/Image-Database/blob/98210cfdef4f4b34194745d6351207cff9f65dd2/SpaceEngineers/IMJG/2025-07-10-17-53-42-877.png)

# Setup
The jump gate capacitor increases the available instant power to all jump gates in the construct.<br />
Capacitors accumulate power over time (with some power losses) and stores it in an internal buffer.<br />
If any jump gate on the construct doesn't have enough power, they can then drain power from all functional capacitors.<br />
Simply placing a capacitor on the grid is all that's required.<br />
*Capacitors can be set to discharge stored power back into the grid but there are significant efficiency losses*

# Standard Capacitor Controls
### "Recharge / Discharge"
This controls whether the capacitor is recharging from grid or discharging to grid.<br />
Capacitors may only contribute to a jump gate whilst in recharge mode.<br />
Capacitors have an efficiency loss while charging and discharging, see: [CapacitorChargingEfficiency](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#capacitorchargeefficiency) and [CapacitorDischargingEfficiency](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#capacitordischargeefficiency)

### "Emissive Color"
This is purely aesthetic and controls the color of the capacitor sections.