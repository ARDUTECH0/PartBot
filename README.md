<p align="right"><a href="README.ar.md"><img src="media/ar.png" height="36" alt="العربية"></a></p>
<p align="center"><img src="media/ardutech.png" width="78" alt="ARDUTECH"></p>
<h1 align="center">PartBot <sup>by ARDUTECH</sup></h1>
<p align="center"><strong>Find a component by name or voice. Open the drawer that lights up.</strong></p>
<p align="center">
<a href="https://github.com/ARDUTECH0/PartBot/releases/download/v5.0.0/ARDUTECH-PartBot.exe"><img src="media/windows.png" height="38" alt="Windows x64"></a>
<a href="https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip"><img src="media/download.png" height="38" alt="Download STL"></a>
<a href="print/"><img src="media/models.png" height="38" alt="3D Models"></a>
<a href="https://www.youtube.com/@ArduTechs"><img src="media/youtube.png" height="38" alt="YouTube"></a>
<a href="mailto:seifemadat@gmail.com?subject=PartBot"><img src="media/order.png" height="38" alt="Custom order"></a>
</p>
<p align="center"><img src="media/find.gif" width="640" alt="PartBot drawer lookup"></p>

## Get started

| I want to… | Start here |
| --- | --- |
| **Try Studio** | [Download PartBot Studio 5.0 for Windows x64](https://github.com/ARDUTECH0/PartBot/releases/download/v5.0.0/ARDUTECH-PartBot.exe). Choose **تجربة بدون جهاز** for demo mode. The desktop interface is in Arabic. |
| **Buy parts** | [Check the fastener and wiring list](print/Assembly.md). Choose the original controller or the C3 mount before ordering. |
| **Print the enclosure** | [Download the print pack](https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip) or [browse the models](print/). The 20 STL files include alternatives and test coupons. |
| **Connect a real unit** | Use a compatible, preprogrammed controller on the same Wi-Fi network. [Release notes and SHA-256](https://github.com/ARDUTECH0/PartBot/releases/tag/v5.0.0). |

## Prototype footage

| [Finding a component](media/find-a-part.mp4) | [Inside PartBot](media/inside-partbot.mp4) |
| --- | --- |
| [![A board retrieved from storage](media/esp32.jpg)](media/find-a-part.mp4) | [![A light diffuser being fitted](media/diffuser.jpg)](media/inside-partbot.mp4) |
| Watch the light move from drawer to drawer and see a component retrieved by hand. | See the dividers, controller, LED strip and diffuser. |

Both clips are silent. Select **Download raw file** on GitHub if your browser does not preview the MP4.

## Using PartBot Studio

1. Assign each part a drawer, optional compartment and quantity. A single drawer can hold several part types.
2. Search by keyboard or voice. Studio matches the name against your inventory and sends the drawer selection to the controller over Wi-Fi.
3. Open the illuminated drawer by hand and check the compartment on screen.
4. Update the record when you move a part. The system uses saved locations and quantities. It does not sense physical moves or count items automatically.

![Windows pairing screen and interactive drawer preview](media/studio.png)

For a PCB build, import an **EasyEDA bill of materials**, review matches and shortages, resolve ambiguous names and confirm the stock deduction. Studio also supports per-drawer colors, lighting modes and JSON project settings.

## Hardware

![The three-drawer prototype](media/workbench.jpg)

| Feature | Three-drawer configuration |
| --- | --- |
| Housing | FDM printed, 212 mm wide × 95 mm deep × 76 mm high, excluding the rear controller enclosure |
| Lighting | 12 addressable WS2812B LEDs in three groups |
| Strip mounting | Side-entry channel, retaining keys and individual diffusers |
| Control | One Wi-Fi controller per base unit with a rear mount option for ESP32-C3 SuperMini |
| Expansion | Horizontal or vertical modules with layout configured in Studio |

![Compartment insert](media/divider.jpg)

## Custom builds

Email **[seifemadat@gmail.com](mailto:seifemadat@gmail.com?subject=PartBot)** with your drawer count, available width, depth and height in centimetres, and the size of your largest component. Include any preference for stacking or compartment layouts. We review fit, cost and lead time before confirming the order.

---

Downloads include the Windows application and exported print meshes. Firmware, editable CAD and development sources are not distributed.

[العربية](README.ar.md) · [ArduTechs on YouTube](https://www.youtube.com/@ArduTechs)
