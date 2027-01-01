<p align="center"><img src="media/ardutech.png" width="76" alt="ARDUTECH"></p>

# PartBot by ARDUTECH

**Where did I put that ESP32?** Type a part name or ask out loud. A light under the matching drawer shows you where to reach. PartBot Studio shows the compartment if you use dividers.

<p align="center">
<a href="https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip"><img src="media/download.png" height="42" alt="Download STL"></a>
<a href="print/"><img src="media/models.png" height="42" alt="3D Models"></a>
<a href="https://www.youtube.com/@ArduTechs"><img src="media/youtube.png" height="42" alt="YouTube"></a>
<a href="mailto:seifemadat@gmail.com?subject=PartBot"><img src="media/order.png" height="42" alt="Custom Order"></a>
</p>

[العربية](README.md) · [Watch the lookup demo](media/find-a-part.mp4) · [See the build](media/inside-partbot.mp4) · [Request a custom unit](mailto:seifemadat@gmail.com?subject=PartBot)

![PartBot highlighting a drawer on the workbench](media/find.gif)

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

**Print files** · [Download the STL pack](https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip) or [browse all 18 models and the assembly guide](print/). Start with the logo test and choose one controller mount. [Watch ArduTechs on YouTube](https://www.youtube.com/@ArduTechs).

Only exported meshes and documentation are provided. Editable CAD, source code, firmware and executables are excluded.
