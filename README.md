![Case A: still air](img/product_wall.png)


# Airflow optimized 3D-Printable Case for Sensirion SEN Sensors

This box is a 3D printable (PLA) box for Sensirion SEN sensors. 

I've spent sone time optimizing the airflow so the exhaust doesn't feed back into the input.

It can be 3D printed for roughly 10-20€.

The device can be powered bei a round 5V DC plug. It has a button (M10) for initiating pairing with a potential Zigbee stack.

## Printed parts

| # | Part | File | Size (mm) |
|---|------|------|-----------|
| 1 | Front shell | `enclosure_1_front_shell` | 83.0 × 63.8 × 35.6 |
| 2 | Back plate (wall mount) | `enclosure_2_back_plate` | 83.0 × 61.4 × 32.0 |
| 3 | Exhaust hood | `enclosure_3_exhaust_hood` | 33.5 × 31.5 × 10.1 |

## Electronics

- Sensirion SEN62/SEN66/SEN68/SEN69 module, JST-GH 6-pin connector
- Seeed XIAO ESP32-C6, I²C at 100 kHz (D9 = SCL, D10 = SDA), 2 x 4.7 kΩ pull-ups to 3V3
- Cheap 5V<->3.3V regulator
- 1x roof-mounted RP-SMA bulkhead jack with 1/4″-36 UNS thread and fixing nut, connected to the XIAO’s U.FL socket via a pigtail cable.
- 1x Pairing button: stainless momentary panel button, M10 x 0.5 thread, Ø 14 mm flat head, ~22 mm long
- 1x DC power socket: panel-mount DC-099 barrel jack, 5.5 x 2.1 mm, for an Ø 11 mm mounting hole, supplied with fixing nut.
- 4x stainless steel Phillips countersunk self-tapping screws, Ø 3.5 mm x 9.5 mm overall length, with Ø 7 mm heads.
  
## Wiring 

![Wiring](img/sim_wiring_schematic.png)

## Firmware

[zigbee_sensirion_sen6x_sensor_fw](https://github.com/h0lad/zigbee_sensirion_sen6x_sensor_fw)

## Assembly

Follow the step renders in `img/` (`assembly_1_hood.png` --- `assembly_6_back_plate.png`):

1. Fit the exhaust hood to the front shell.
2. Fit the side button
3. Fit the jacks
4. Seat the SEN69C module
5. Fit the XIAO ESP32-C6 and wire it up per the schematic
6. Fit the back plate and mount the case on the wall

## Airflow simulation

![Case A: still air](img/sim_cfd_A_velocity.png)

![Case C: draft -X into the hood opening](img/sim_cfd_C_velocity.png)

## Licence

CERN Open Hardware Licence v2 — Strongly Reciprocal (CERN-OHL-S-2.0)
