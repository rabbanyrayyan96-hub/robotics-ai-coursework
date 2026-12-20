# Smart Room Lighting: Light Intensity and Direction-Aware Occupancy

A mixed-signal system where a lamp turns on **only if the room is dark and someone is inside**. Simulated in Proteus (SPICE). Electronics final project (RKD202), Group 9.

## How it works
- **Analog block:** a potentiometer stands in for an LDR; an **LM741 op-amp comparator** produces a dark/bright signal
- **Digital block:** two push buttons model entry and exit step sensors; a **74LS192 up/down counter** tracks the number of people, shown on a 7-segment display via a **74LS47** BCD decoder
- **Decision logic:** AND/OR gates combine "occupied" and "dark" to drive the lamp
- Verified with virtual oscilloscope traces in the mixed-signal simulation

## Files
- `Laporan_Elektronika.pdf`: full report (Indonesian)

## Team
Arjuna Yovi Anggara, Aulia Bimo Rahmanto, Aulia Rizky Arief Wicaksono, Khanza Audriec Alva Javier, Rayyan Rabbani Basith
