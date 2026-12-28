# Christmas Ornament

- This is a 555 LED Chaser that flashes 10 LEDs in a sequence. It uses a 4017 io to drive the LEDs and is fully custom made in Kicad. It also
functions as an ornament to hang on your christmas tree

![3d-render](https://cdn.hackclub.com/01a29529-faaa-7f36-b829-ebc3329b8a74/Screenshot%202026-12-20%20at%2011.39.46%E2%80%AFPM.png)
 
![schematic](https://cdn.hackclub.com/01a29529-f8b7-7dcd-959e-48b58ee93957/Screenshot%202026-12-21%20at%202.04.30%E2%80%AFAM.png)

![Ipcb-file](https://cdn.hackclub.com/01a29529-f999-78e1-b6f7-d997a49c54f5/Screenshot%202026-12-20%20at%2011.44.30%E2%80%AFPM.png)



## costs

1uF electrolytic cap - 1x - ~$0.15
0.01uF ceramic disc cap - 1x - ~$0.25
3mm LED - 10x - ~$0.18 (~$1.80)
2-pin vertical header (2.54mm) - 1x - ~$0.20
1k resistor (1/4W) - 1x - ~$0.10
470 resistor (1/4W) - 1x - ~$0.10
50k trimmer pot (T93YA) - 1x - $2.19
CD4017BE (DIP-16) - 1x - $1.39
NE555P (DIP-8) - 1x - $0.59

parts total: ~$6.77
jlcpcb (5x 2-layer pcbs): $2.00
total: ~$8.77

## How it works

This is a 2-layer, 94.55 x 94.55 mm through-hole PCB ornament. An `NE555P` timer (`U3`) generates a clock signal whose speed can be adjusted using the 50k potentiometer (`RV1`), with `R13` (1k), `C2` (0.01uF), and `C3` (1uF) setting the timing behavior. That clock drives a `CD4017` decade counter (`U2`), which lights up the ten 3mm LEDs (`D1`–`D10`) one after another in a chaser pattern, with `R1` (470Ω) limiting current. Because the entire circuit uses discrete ICs, there is no microcontroller or firmware.

## setup and usage

1. **View the design files:** Open `christmas-ornaments.kicad_pro` in KiCad to inspect `christmas-ornaments.kicad_sch` and `christmas-ornaments.kicad_pcb`. If you're opening it on another computer, make sure the custom `N16` footprint library for `U2` (referenced in `fp-lib-table`) is available.
2. **Manufacture the PCB:** Upload the Gerber and drill archive from the `Gerbers/` folder to a PCB manufacturer (2-layer, 1.6 mm FR4).
3. **Assemble:** Solder all through-hole components (`U2`, `U3`, `D1`–`D10`, `R1`, `R13`, `C2`, `C3`, `RV1`, and `J1`) onto the board, matching the polarity of the LEDs and electrolytic capacitor `C3`.
4. **Use:** Connect power to the 2-pin header `J1` and turn the `RV1` potentiometer to change how fast the LEDs chase.

## AI usage

I did not use AI to design the schematic or PCB. 
