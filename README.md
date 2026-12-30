# SonoraBot

A dual-ESP32 desktop speaker with a round touchscreen, two microphones and a push-button rotary encoder.

## Assembly

![Assembled SonoraBot with its round front display and top-mounted volume knob](images/assembly.png)

## Exploded view

![Exploded view showing the enclosure halves, display, speakers and internal electronics](images/exploded.png)

[Assembly instructions](Mechanical/Assembly-Guide.md) · [SolidWorks assembly](Mechanical/SolidWorks/SonoraBot.SLDASM)

## Project files

| Directory | Contents |
| --- | --- |
| [Mechanical](Mechanical) | [Interactive assembly](Mechanical/C1-E2.html) (download and open in a browser), [SolidWorks assembly and parts](Mechanical/SolidWorks), [printable STL files](Mechanical/STL) |
| [Electronics](Electronics) | [EasyEDA Pro project](Electronics/JLCEDA), [KiCad projects](Electronics/KiCad), [parts and purchasing spreadsheet](Electronics/Parts-and-Purchasing.xlsx), [design notes](Electronics/Design-Notes.md) |

The current build pairs the E2 enclosure with E3 electronics. Voice interaction during playback and a five-minute voice wake window after playback stops are firmware goals. After that window, pressing the knob wakes the speaker. Firmware implementation and assembled hardware testing are pending.
