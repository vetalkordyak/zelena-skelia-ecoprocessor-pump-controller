# Hardware: printed circuit board and enclosures

*(Українською — [нижче](#залізо-друкована-плата-й-корпуси).)*

Variant **F** is the printed circuit board (PCB) in a 3-module DIN case; variant **M** is built from ready-made
modules in a 4-module DIN case and needs no board. Neither has been built and tested yet.

| Folder | What is inside |
|--------|----------------|
| [`kicad/f/`](./kicad/f) | KiCad 10 project: [schematic](./kicad/f/pump_f.kicad_sch), [layout](./kicad/f/pump_f.kicad_pcb), library parts in `lib/`, pictures in `renders/` |
| [`kicad/f/production/`](./kicad/f/production) | files for JLCPCB: Gerber, BOM and CPL; what to upload and choose is in [`docs/ordering.md`](../docs/ordering.md) |
| [`enclosure/output/f/`](./enclosure/output/f) | case F: STL to print, STEP and FCStd (FreeCAD) to edit |
| [`enclosure/output/m/`](./enclosure/output/m) | case M: the same, plus the wiring drawing |
| [`3d-view/`](./3d-view) | 3D view; open in the browser: [variant F](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f), [variant M](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

**Printing material** (no supports; never PLA):

| Part | Case F | Case M |
|------|--------|--------|
| base | **ASA** | **ASA** |
| cover, trays | PETG; ASA if the box gets hotter than +50 °C | **ASA** |
| deck (F) / wall (M) | PETG; ASA if the box gets hotter than +50 °C | **ASA** |
| latch | PETG | PETG or ASA |
| spacer (F) / fit gauge (M) | PETG | PETG or ASA |

Assembly: [variant F](../docs/assembly-f.md), [variant M](../docs/assembly-m.md), [wiring of M](../docs/wiring-m.md).

**License: CC BY-NC-SA 4.0**, see [`LICENSE-HARDWARE.md`](../LICENSE-HARDWARE.md): build and change it for yourself,
credit the author, no commercial use.

**Library parts by others** keep their own terms. Symbols, footprints and 3D models from the KiCad library are
CC-BY-SA 4.0 with the KiCad library exception. The footprints of the WAGO 2060-451 terminal, the ribbon-cable header
and the fuse holder were converted from the EasyEDA/LCSC library.

---

# Залізо: друкована плата й корпуси

Варіант **F** — друкована плата в DIN-корпусі на 3 модулі; варіант **M** складається з готових модулів у
DIN-корпусі на 4 модулі, плата йому не потрібна. Жоден із них ще не зібраний і не випробуваний.

| Папка | Що всередині |
|-------|--------------|
| [`kicad/f/`](./kicad/f) | проєкт KiCad 10: [схема](./kicad/f/pump_f.kicad_sch), [плата](./kicad/f/pump_f.kicad_pcb), бібліотечні деталі в `lib/`, зображення в `renders/` |
| [`kicad/f/production/`](./kicad/f/production) | файли для JLCPCB: Gerber, BOM і CPL; що завантажити й вибрати — у [`docs/ordering.md`](../docs/ordering.md) |
| [`enclosure/output/f/`](./enclosure/output/f) | корпус F: STL для друку, STEP і FCStd (FreeCAD) для редагування |
| [`enclosure/output/m/`](./enclosure/output/m) | корпус M: те саме і схема проводки |
| [`3d-view/`](./3d-view) | 3D-вигляд; відкрити в браузері: [варіант F](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f), [варіант M](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

**Матеріал для друку** (без підтримок; PLA не можна):

| Деталь | Корпус F | Корпус M |
|--------|----------|----------|
| основа | **ASA** | **ASA** |
| кришка, лотки | PETG; ASA, якщо в боксі буває понад +50 °C | **ASA** |
| перегородка (F) / стінка (M) | PETG; ASA, якщо в боксі буває понад +50 °C | **ASA** |
| засувка | PETG | PETG або ASA |
| проставка (F) / шаблон (M) | PETG | PETG або ASA |

Складання: [варіант F](../docs/assembly-f.md), [варіант M](../docs/assembly-m.md), [проводка M](../docs/wiring-m.md).

**Ліцензія: CC BY-NC-SA 4.0**, див. [`LICENSE-HARDWARE.md`](../LICENSE-HARDWARE.md): робити й змінювати для себе
можна, із зазначенням автора, без комерційного використання.

**Чужі бібліотечні деталі** мають власні умови. Символи, посадкові місця й 3D-моделі з бібліотеки KiCad —
CC-BY-SA 4.0 з винятком бібліотеки KiCad. Посадкові місця клеми WAGO 2060-451, роз'єму шлейфа й
тримача запобіжника перетворені з бібліотеки EasyEDA/LCSC.
