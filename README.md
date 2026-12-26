# Cocoa-Badge
This PCB badge is a badge I made for Cocoa SF, a website-jam satellite event run by Hack Club! It features a switch to turn the PCB on and off, 3 LEDs wired in parallel, and 2 3V coin cell batteries to sustain all 3 LEDs. I have the honor of hosting this event January 16th, 2027. If you're interested in attending a Cocoa near you, check out: https://cocoa.hackclub.com/
## Bill of Materials
* 3x 1.5KΩ Resistor
* 3x 5mm White, Blue, or Pink LEDs (3V-3.2V)
* 1x SPDT 3mm Slide Switch
* 2x CR2032 Coin Battery
* 2x MY-2032-12-R-SMD Coin Battery Holder

Since I'm not purchasing these PCBs with assembly, the board itself is a lot cheaper to manufacture, coming out to a total of about ~$29.68 to manufacture 5 boards. That being said, the components add about ~$3.00 to the total price per PCB, as they're through-hole components. Both of these price points do not account for tax.

<img height="600" alt="Screenshot 2026-12-25 153515" src="https://github.com/user-attachments/assets/71def1c0-1cbe-4990-970b-8a55ae9b59b5" />

## PCB Art & Design
I vectorized the general Cocoa logo and altered the coloring to create silkscreen and copper art for the PCB. I also included a space for participants to write their names.

<img height="600" alt="Screenshot 2026-12-25 152847" src="https://github.com/user-attachments/assets/bd45ef26-7d47-4b40-bb3a-dbfc96ed667e" />

## Schematic & PCB Layout
In order to support the 3 LEDs, each having a forward voltage of 3V-3.2V, the circuit uses 2 3V coin cell batteries. The switch controls power to the LEDs and resistors which are wired in parallel.

<img height="600" alt="Screenshot 2026-12-25 154024" src="https://github.com/user-attachments/assets/03a94f21-20c1-42a6-bab9-8fe1e52c9e12" />

In terms of PCB layout, I wanted to work around the design of the Cocoa logo while also showing elements of the circuit. To do so (and to make wiring more convenient), I used vias to alternate between the front and back of the circuit board, allowing for some routing to peek out in the negative space of the board.

<img height="600" alt="Screenshot 2026-12-25 233459" src="https://github.com/user-attachments/assets/03b522a0-f0a1-49b7-8854-20b0807131c3" />

## 3D View
Overall I'm very happy with the result. The circuit isn't super complex, as I was on a time crunch, but I'm still satisfied with the aesthetics of the board and how it turned out. :)

<img height="600" alt="Screenshot 2026-12-25 233702" src="https://github.com/user-attachments/assets/254df03a-e356-4cb5-9188-0227bc478aae" />
