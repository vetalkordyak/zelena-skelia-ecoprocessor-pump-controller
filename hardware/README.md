# Hardware: printed circuit board and enclosures

*(Українською — [нижче](#залізо-друкована-плата-й-корпуси).)*

Variant **H** (recommended) is two boards with ready-made modules in a 3-module DIN case. Variant **F** is the printed circuit board (PCB) in a 3-module DIN case; variant **M** is built from ready-made
modules in a 4-module DIN case and needs no board. None has been built and tested yet.

| Folder | What is inside |
|--------|----------------|
| ★ [`kicad/h/`](./kicad/h) | variant H: [schematic](./kicad/h/pump_h.kicad_sch), [mains board](./kicad/h/pump_h_power.kicad_pcb), [logic board](./kicad/h/pump_h_logic.kicad_pcb), [1:1 print](./kicad/h/print_1to1.pdf), Gerber files in `production/` |
| ★ [`enclosure/output/h/`](./enclosure/output/h) | case H: STL to print, STEP to edit |
| [`kicad/f/`](./kicad/f) | KiCad 10 project: [schematic](./kicad/f/pump_f.kicad_sch), [layout](./kicad/f/pump_f.kicad_pcb), library parts in `lib/`, pictures in `renders/` |
| [`kicad/f/production/`](./kicad/f/production) | files for JLCPCB: Gerber, BOM and CPL; what to upload and choose is in [`docs/ordering.md`](../docs/ordering.md) |
| [`enclosure/output/f/`](./enclosure/output/f) | case F: STL to print, STEP and FCStd (FreeCAD) to edit |
| [`enclosure/output/m/`](./enclosure/output/m) | case M: the same, plus the wiring drawing |
| [`3d-view/`](./3d-view) | 3D view; open in the browser: [variant H](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#h), [boards H](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#hb), [variant F](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f), [variant M](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

**Printing material** (never PLA). Case H: base and cover **ASA**, the rest PETG or ASA; only the deck needs supports. Cases F and M, no supports:

| Part | Case F | Case M |
|------|--------|--------|
| base | **ASA** | **ASA** |
| cover, trays | PETG; ASA if the box gets hotter than +50 °C | **ASA** |
| deck (F) / wall (M) | PETG; ASA if the box gets hotter than +50 °C | **ASA** |
| latch | PETG | PETG or ASA |
| spacer (F) / fit gauge (M) | PETG | PETG or ASA |

Assembly: [variant H](../docs/assembly-h.md), [variant F](../docs/assembly-f.md), [variant M](../docs/assembly-m.md), [wiring of M](../docs/wiring-m.md).

**License: CC BY-NC-SA 4.0**, see [`LICENSE-HARDWARE.md`](../LICENSE-HARDWARE.md): build and change it for yourself,
credit the author, no commercial use.

**Library parts by others** keep their own terms. Symbols, footprints and 3D models from the KiCad library are
CC-BY-SA 4.0 with the KiCad library exception. The footprints of the WAGO 2060-451 terminal, the ribbon-cable header
and the fuse holder were converted from the EasyEDA/LCSC library.

---

# Залізо: друкована плата й корпуси

Варіант **H** (рекомендований) — дві плати з готовими модулями в DIN-корпусі на 3 модулі. Варіант **F** — друкована плата в DIN-корпусі на 3 модулі; варіант **M** складається з готових модулів у
DIN-корпусі на 4 модулі, плата йому не потрібна. Жоден із них ще не зібраний і не випробуваний.

| Папка | Що всередині |
|-------|--------------|
| ★ [`kicad/h/`](./kicad/h) | варіант H: [схема](./kicad/h/pump_h.kicad_sch), [плата 230 В](./kicad/h/pump_h_power.kicad_pcb), [плата логіки](./kicad/h/pump_h_logic.kicad_pcb), [роздруківка 1:1](./kicad/h/print_1to1.pdf), Gerber у `production/` |
| ★ [`enclosure/output/h/`](./enclosure/output/h) | корпус H: STL для друку, STEP для редагування |
| [`kicad/f/`](./kicad/f) | проєкт KiCad 10: [схема](./kicad/f/pump_f.kicad_sch), [плата](./kicad/f/pump_f.kicad_pcb), бібліотечні деталі в `lib/`, зображення в `renders/` |
| [`kicad/f/production/`](./kicad/f/production) | файли для JLCPCB: Gerber, BOM і CPL; що завантажити й вибрати — у [`docs/ordering.md`](../docs/ordering.md) |
| [`enclosure/output/f/`](./enclosure/output/f) | корпус F: STL для друку, STEP і FCStd (FreeCAD) для редагування |
| [`enclosure/output/m/`](./enclosure/output/m) | корпус M: те саме і схема проводки |
| [`3d-view/`](./3d-view) | 3D-вигляд; відкрити в браузері: [варіант H](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#h), [плати H](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#hb), [варіант F](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f), [варіант M](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

**Матеріал для друку** (PLA не можна). Корпус H: основа й кришка — **ASA**, решта — PETG або ASA; підпори лише для екрана (`deck`). Корпуси F і M, без підтримок:

| Деталь | Корпус F | Корпус M |
|--------|----------|----------|
| основа | **ASA** | **ASA** |
| кришка, лотки | PETG; ASA, якщо в боксі буває понад +50 °C | **ASA** |
| перегородка (F) / стінка (M) | PETG; ASA, якщо в боксі буває понад +50 °C | **ASA** |
| засувка | PETG | PETG або ASA |
| проставка (F) / шаблон (M) | PETG | PETG або ASA |

Складання: [варіант H](../docs/assembly-h.md), [варіант F](../docs/assembly-f.md), [варіант M](../docs/assembly-m.md), [проводка M](../docs/wiring-m.md).

**Ліцензія: CC BY-NC-SA 4.0**, див. [`LICENSE-HARDWARE.md`](../LICENSE-HARDWARE.md): робити й змінювати для себе
можна, із зазначенням автора, без комерційного використання.

**Чужі бібліотечні деталі** мають власні умови. Символи, посадкові місця й 3D-моделі з бібліотеки KiCad —
CC-BY-SA 4.0 з винятком бібліотеки KiCad. Посадкові місця клеми WAGO 2060-451, роз'єму шлейфа й
тримача запобіжника перетворені з бібліотеки EasyEDA/LCSC.
