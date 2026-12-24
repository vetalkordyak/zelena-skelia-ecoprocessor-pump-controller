# What to order / Що замовити

[English](#english) · [Українська](#українська)

## English

You order and pay for everything yourself. Prices and links are **as of 2026-12-22**; check them before you buy.

- ★ [Variant H](#variant-h-two-boards-and-ready-made-modules), **recommended**: two boards you solder yourself and ready-made modules, 3-module DIN case.
- [Variant M](#variant-m-ready-made-modules): ready-made modules, 4-module DIN case, some soldering in the wires.
- [Variant F](#variant-f-printed-circuit-board): a printed circuit board (PCB) assembled by JLCPCB, 3-module DIN case, no soldering of the board.

All are meant for a box in the shade with up to **+45 °C** of air around the case. +60 °C (sun) is the worst case.

### Variant H: two boards and ready-made modules

**The recommended variant.** Parts: [table with arduino.ua links](../README.md#1-components). Only the boards are described here.

| Board | File to upload | Size |
|---|---|---|
| mains (230 V) | [`pump_h_power_gerbers.zip`](../hardware/kicad/h/production/pump_h_power_gerbers.zip) | 51 × 61.5 mm |
| logic (ESP32) | [`pump_h_logic_gerbers.zip`](../hardware/kicad/h/production/pump_h_logic_gerbers.zip) | 48 × 57.5 mm |

| Option | Value |
|---|---|
| Quantity | 5 (usually the minimum) |
| Material, layers, thickness | FR-4, 2 layers, 1.6 mm |
| Copper, finish | 1 oz, HASL |
| Min. track / hole | 0.4 mm / 0.3 mm |
| Colour | any |
| Assembly, stencil | no |

- **Order the two boards as separate items** in one cart, not as a panel: PCBWay priced a panel with two different boards about ten times higher.
- The two long plated slots 1.4 × 4 mm on the mains board are intentional.
- **What it cost the author at [PCBWay](https://www.pcbway.com/)** (checkout to Ukraine, 2026-12-24, 5 pcs of each board):

  | | USD |
  |---|---|
  | mains board, 5 pcs | 5.00 |
  | logic board, 5 pcs | 5.00 |
  | PostNL delivery, 11–33 working days | 9.15 |
  | card fee | 0.94 |
  | **Total** | **≈ 20** (≈ 15, about 680 UAH, with a $5 coupon) |

  Courier delivery (DHL) was about $110. Prices change: check them before you order.
- Before you pay, try the parts on the 1:1 print: [assembly-h.md](./assembly-h.md), section 1.

### Variant M: ready-made modules

#### Modules

| What | Choose | Price / link |
|----|-------|------|
| Dimmer | **RobotDyn 8A-Standard** (BTA16-600B; **keep** the heatsink). Not DimmerLink (another interface), not 4A (no heatsink), not 16/24A (too big) | 137.90 UAH, [AliExpress 32802025086](https://www.aliexpress.com/item/32802025086.html) |
| Controller | **ESP32-C3 SuperMini**, USB-C, **with soldered pins** | ≈ 149–150 UAH: [Rozenda](https://prom.ua/p3260886692-esp32-supermini-plata.html), [5volt](https://prom.ua/p2621802851-modul-esp32-supermini.html); AliExpress ≈ 136 UAH |
| Power supply | **HLK-PM01** (5 V 0.6 A, 34×20.2×15 mm), original Hi-Link. HLK-5M05 is bigger and does not fit | price not checked |
| Current sensor | **ACS712-5A** (board 31–31.5×13 mm, 185 mV/A), with soldered pins. The chip must be marked **ELC-05B**, not 20A or 30A | [AliExpress 1005008375334741](https://www.aliexpress.com/item/1005008375334741.html) |

> ⚠️ **Heat limit.** At +45 °C around the case, the air inside is ≈ 58.6 °C, and HLK-PM01 is rated up to +60 °C:
> there is **almost no margin, and +60 °C around the case is outside its limits**. MEAN WELL **IRM-03-5** (37×24×15 mm, full load up to +70 °C) is
> a cooler choice, but it is **bigger than the HLK-PM01 pocket**, so you would have to change the case. It costs ≈ 430 UAH without VAT, 2–4 weeks to order:
> [RCS (IRM-03-5S)](https://www.rcscomponents.kiev.ua/product/irm-03-5s_147706.html).

#### Small parts

| What | Parameters |
|----|-----------|
| Fuse | **T5 A**, 5×20 mm, slow (T): Littelfuse 0215005.MXP or Schurter FST 0034.3124. **Measure** the pump's inrush current before the final choice |
| 5×20 fuse holder, **covered**, up to 25 × 11.5 × 12.7 mm, pins down | **PTF-78** with a cover (24.4 × 10.5 × 9.4 mm; Littelfuse 0PTF0078P or similar) or **Schurter OGN 0031.8201** + cover **0853.0551**. BLX-A and in-line holders do not fit. Do not use an open holder |
| Varistor | 14D431K (275 V AC), for example LCSC C137830 |
| Snubber (the RobotDyn 8A does not have one) | **100 Ω 1 W** resistor + **22 nF X2 275 V AC** capacitor, body up to 18 × 6 × 12 mm |
| Low-voltage parts, soldered into the wires | resistors **10 kΩ, 12 kΩ, 1 kΩ** (0.25 W), 100 nF capacitor, 3 mm LED |
| IN and PUMP terminals | 2 × screw terminal strip with 2 poles, **2.5 mm², 8 mm pitch**, ≈ 16 × 16.2 × 15 mm, 450 V 24 A (a piece of polypropylene strip, Phoenix EC 2,5 or similar) |
| N junction | **WAGO 221-413** (3 wires, up to 4 mm²), genuine |
| Ferrules | 0.75 mm² (10 pcs) and **twin 2×0.75 mm²** (10 pcs), 8 mm, with spares for practice: Phoenix AI-TWIN 2×0,75-8 or similar |
| Crimping tool | for 0.14–6 mm² ferrules (DIN 46228) **with TWIN support**: Phoenix CRIMPFOX 6T or an ordinary square/hexagonal one |
| Mains wire | **silicone 0.75 mm², 300/500 V, 180 °C (SiF), Ø ≤ 2.4 mm**, ≈ 1 m |
| Low-voltage wire | ready-made female–female Dupont wires, 20 cm, 0.14–0.25 mm², Ø ≤ 1.3 mm, ≈ 15 pcs (half of them get cut) |
| Heat-shrink | with glue, **≥ 105 °C, 600 V**: Ø3 and Ø6 mm for the 230 V joints (2 layers); thin Ø1.5, 2.5 and 4 mm for the 10 low-voltage joints and bare leads |
| Cable ties | ≤ 2.5 mm, ≈ 25 pcs |
| Inserts and screws | **brass M3 heat-set** inserts, 3 pcs, **Ø4.2 × 4 mm**; **M3×6** screws, 3 pcs |
| Buzzer (**optional**) | passive, with an N-MOSFET, outside the case: see [assembly-m.md](./assembly-m.md) |
| Filament | **ASA** ≈ 120 g for the base, wall, tray and cover; PETG only for the latch and the gauge |

#### Printing

Print the 6 files `*_m.stl` from [`output/m/`](../hardware/enclosure/output/m/), **without supports**.

- The base, wall, tray and cover must be **ASA** (HDT ≥ 93 °C, for example Prusament ASA): it is ≈ 80 °C near the heatsink at
  +45 °C around the case, and PETG is good only up to 70 °C. The wall and tray insulate 230 V from low voltage. ASA needs an enclosed printer.
  PLA is not suitable: it softens at ~55–60 °C.
- Walls between mains and low voltage: **≥ 1.2 mm, 3 perimeters**. Do not reduce this in the slicer.
- **Never tape over or cover the ventilation slots** (2 mm).

How to build it: [assembly-m.md](./assembly-m.md).

### Variant F: printed circuit board

You order one 100×84 mm panel from JLCPCB, fully assembled, and snap it into two boards by hand.

#### Files to upload

| File | Where |
|------|-------|
| [`pump_f_gerber.zip`](../hardware/kicad/f/production/pump_f_gerber.zip) | board order page (Gerber + drilling) |
| [`bom.csv`](../hardware/kicad/f/production/bom.csv) | PCB Assembly → BOM |
| [`cpl.csv`](../hardware/kicad/f/production/cpl.csv) | PCB Assembly → CPL |

#### Order settings

| Field | Value |
|------|----------|
| Layers / Dimensions | 2 / 100 × 84 mm |
| PCB Qty | 5 (the minimum) |
| Different Design | **2**: the panel holds two different boards; there may be an extra charge |
| Delivery Format | as in the file (the panel is already drawn, do not add rails) |
| Thickness / Copper | 1.6 mm / **1 oz** |
| Material | FR-4, **TG155** if offered |
| PCB Assembly | **Economic**, Top Side, 2 pcs (the minimum) |
| Confirm Parts Placement | **yes** |

Paste this comment into the order:

> Panel of two boards joined by mouse-bite tabs. Deliver as one piece, do not depanel. Assemble the through-hole parts too.
> Trim leads to max 1.5 mm. C3 and C10 are polarised tantalum capacitors: the + (band) side must be on pad 1.
> Please check their polarity and confirm in writing before production.

Check that every part in the BOM is in stock before you order.

#### Before you pay: check the placement picture

Some rotation angles in `cpl.csv` could not be verified without a real order. Compare the JLCPCB picture with
[our render](../hardware/kicad/f/renders/panel_top.png) and tick every row:

| Parts | What must match |
|--------|-----------------|
| ⚠️ ☐ **C3, C10 — FIRST** (tantalum; reversed, they **explode**) | the "+" band is on pad **1**: on C3 (plus is V_RAW) and on C10 (plus is +5V) it is at the **bottom**, as in the render. C10 has no name in the render: it is the yellow part next to USB-C. Their angle in `cpl.csv` is **not verified** (0° or 180°) |
| ☐ U2, U3, U4, U5, U6, U7, U8 | the dot or key is at the first pin |
| ☐ U10 (ESP32) | the antenna points to the outer edge of the board, not inwards |
| ☐ Q1 (triac) | the wide tab is on the large copper area, the three legs are on their pads |
| ☐ Q2, Q3 | one leg on one side, two on the other, as in the render |
| ☐ D1, D2, D3, D4, D5, D6 | the band (cathode) is on the same side as in the render |
| ☐ J1, J2, J6, J7, J8, J9, J10, J11 (WAGO terminals) | the wire opening is on the **right** (in the panel picture) |
| ☐ J3 (USB) | the opening faces outwards, over the board edge; check the **position** on the pads, not only the angle |
| ☐ J4, J5 (ribbon) | the key notch is on the same side as in the render |
| ☐ BZ1 (buzzer) | "+" is on pad **1** ("+" mark on the board), the cut corner is opposite, as in the render; the angle in `cpl.csv` is not verified |
| ☐ PS1 (power supply) | angle and **position**: all five pins go into the holes |
| ☐ RV1 (varistor) | **position**: both leads are in the holes, the disc does not lie on its neighbours |

**If you cannot see the "+" band of C3 or C10 in the picture**, write to the JLCPCB engineer: *"Please confirm
that the positive (band) side of C3 and C10 (C8024) is on pad 1."* **Do not pay until you have a written answer.**

If something is rotated or shifted, correct it right on the page. If you are not sure, say so in the order comment
and ask the JLCPCB engineer to check it.

#### Price

Assembly of 2 panels is **≈ $73–75** (JLCPCB rates, December 2026). The boards, parts, delivery, taxes and a possible charge
for two designs are **not included**: the cart shows the exact sum. If JLCPCB moves the order to Standard PCBA, assembly is about $178–180.

#### Buy separately

| What | Parameters |
|----|-----------|
| Fuse | **T5 A, 5×20 mm**, slow (Littelfuse 0215005.MXP, LCSC C142718) |
| Ribbon | 2×5, **1.27 mm** pitch, female IDC connectors on both ends, straight (1:1), **≈ 130 mm** |
| Mains wire | only **very soft (fine-stranded)** silicone, **0.75 mm², 300/500 V**, −60…+180 °C, outer diameter up to 2.4 mm; it must bend to a 2.1 mm radius. **No PVC, no ferrules.** ≈ 0.5 m brown and 0.5 m blue |
| Case terminals (**before printing**) | **E.NEXT e.tc.stand.12.10 (s016003)**, 400 V 10 A, a 12-pole strip; you cut off 2 × 2 poles ([vencon.ua](https://vencon.ua), 41 UAH in December 2026). Alternative: RS PRO 703-3833, 400 V, 8 mm pitch, with the printed `spacer_f.stl` × 2. Buy and measure first: see the table in [assembly-f.md](./assembly-f.md) |
| Inserts (**before printing**) | 3 brass heat-set M3, **outer Ø4.2 mm, length 4 mm** (holes in the model are Ø4.0 × 5 mm) |
| Screws, ties | M3×6 pan head, 1 pc (board); **M3×6 countersunk**, 2 pcs (cover; M3×8 is too long); 4 cable ties, 2.5 mm |
| Light guide | clear PMMA rod Ø3 mm, 10 mm |
| Plug, lacquer | silicone USB-C plug; protective (conformal) lacquer |
| Protection in the box | **6 A breaker (B6 or C6)** in front of the controller and a 30 mA RCD |
| Filament | **ASA for the base**, PETG for the rest; ≈ 100 g in total. If the box gets hotter than +50 °C, print everything in ASA |
| Spare antenna | only if Wi-Fi turns out weak: order an **ESP32-C3-WROOM-02U** module and a U.FL antenna |

Print the 6 parts `*_f.stl` from [`output/f/`](../hardware/enclosure/output/f/) without supports (`spacer_f.stl` only for RS PRO terminals).
Printing and building: [assembly-f.md](./assembly-f.md).

## Українська

Усе замовляєте й оплачуєте ви самі. Ціни й посилання — **станом на 2026-12-22**; перевірте їх перед покупкою.

- ★ [Варіант H](#варіант-h-дві-плати-й-готові-модулі), **рекомендований**: дві плати, які паяєте самі, і готові модулі, DIN-корпус на 3 модулі.
- [Варіант M](#варіант-m-готові-модулі): готові модулі, DIN-корпус на 4 модулі, трохи пайки в дротах.
- [Варіант F](#варіант-f-друкована-плата): друкована плата, яку збирає JLCPCB, DIN-корпус на 3 модулі, паяти плату не треба.

Усі розраховані на бокс у тіні, де повітря навколо корпусу до **+45 °C**. +60 °C (сонце) — найгірший випадок.

### Варіант H: дві плати й готові модулі

**Рекомендований варіант.** Деталі — [таблиця з посиланнями на arduino.ua](../README_uk.md#1-компоненти). Нижче — лише плати.

| Плата | Файл для завантаження | Розмір |
|---|---|---|
| 230 В | [`pump_h_power_gerbers.zip`](../hardware/kicad/h/production/pump_h_power_gerbers.zip) | 51 × 61,5 мм |
| логіки (ESP32) | [`pump_h_logic_gerbers.zip`](../hardware/kicad/h/production/pump_h_logic_gerbers.zip) | 48 × 57,5 мм |

| Параметр | Значення |
|---|---|
| Кількість | 5 (зазвичай це мінімум) |
| Матеріал, шари, товщина | FR-4, 2 шари, 1,6 мм |
| Мідь, покриття | 1 oz, HASL |
| Мін. доріжка / отвір | 0,4 мм / 0,3 мм |
| Колір | будь-який |
| Монтаж деталей, трафарет | ні |

- **Замовляйте дві плати окремими позиціями** в одному кошику, не панеллю: панель із двома різними платами PCBWay порахував удесятеро дорожче.
- Два довгі металізовані отвори 1,4 × 4 мм на платі 230 В — навмисні.
- **Скільки вийшло в автора на [PCBWay](https://www.pcbway.com/)** (оформлення в Україну, 24.12.2026, по 5 шт. кожної плати):

  | | USD |
  |---|---|
  | плата 230 В, 5 шт. | 5,00 |
  | плата логіки, 5 шт. | 5,00 |
  | доставка PostNL, 11–33 робочі дні | 9,15 |
  | комісія за картку | 0,94 |
  | **Разом** | **≈ 20** (з купоном на $5 — ≈ 15, близько 680 грн) |

  Кур'єром (DHL) доставка коштувала близько $110. Ціни змінюються: перевірте перед замовленням.
- До оплати приміряйте деталі на роздруківці 1:1: [assembly-h.md](./assembly-h.md), розділ 1.

### Варіант M: готові модулі

#### Модулі

| Що | Вибір | Ціна / посилання |
|----|-------|------|
| Димер | **RobotDyn 8A-Standard** (BTA16-600B; радіатор **лишіть**). Не DimmerLink (інший інтерфейс), не 4A (без радіатора), не 16/24A (завеликий) | 137,90 грн, [AliExpress 32802025086](https://www.aliexpress.com/item/32802025086.html) |
| Контролер | **ESP32-C3 SuperMini**, USB-C, **із запаяними штирями** | ≈ 149–150 грн: [Rozenda](https://prom.ua/p3260886692-esp32-supermini-plata.html), [5volt](https://prom.ua/p2621802851-modul-esp32-supermini.html); AliExpress ≈ 136 грн |
| Блок живлення | **HLK-PM01** (5 В 0,6 А, 34×20,2×15 мм), оригінал Hi-Link. HLK-5M05 більший і не стає | ціну не перевіряли |
| Датчик струму | **ACS712-5A** (плата 31–31,5×13 мм, 185 мВ/А), із запаяними штирями. На мікросхемі має бути **ELC-05B**, а не 20A чи 30A | [AliExpress 1005008375334741](https://www.aliexpress.com/item/1005008375334741.html) |

> ⚠️ **Межа нагріву.** При +45 °C навколо корпусу повітря всередині ≈ 58,6 °C, а HLK-PM01 розрахований до +60 °C:
> **запасу майже немає, а +60 °C навколо корпусу — поза його межами**. MEAN WELL **IRM-03-5** (37×24×15 мм, повне навантаження до +70 °C) краще
> тримає нагрів, але він **більший за кишеню HLK-PM01**, тож корпус довелося б змінювати. Коштує ≈ 430 грн без ПДВ, під замовлення 2–4 тижні:
> [RCS (IRM-03-5S)](https://www.rcscomponents.kiev.ua/product/irm-03-5s_147706.html).

#### Дрібниці

| Що | Параметри |
|----|-----------|
| Запобіжник | **T5 А**, 5×20 мм, повільний (T): Littelfuse 0215005.MXP або Schurter FST 0034.3124. Перед остаточним вибором **виміряйте** пусковий струм насоса |
| Тримач 5×20, **закритий**, до 25 × 11,5 × 12,7 мм, ніжки вниз | **PTF-78** з кришкою (24,4 × 10,5 × 9,4 мм; Littelfuse 0PTF0078P або аналог) чи **Schurter OGN 0031.8201** + кришка **0853.0551**. BLX-A і тримачі «на дріт» не влазять. Відкритий тримач не ставити |
| Варистор | 14D431K (275 В AC), наприклад LCSC C137830 |
| Снабер (у RobotDyn 8A його немає) | резистор **100 Ом 1 Вт** + конденсатор **22 нФ X2 275 В AC**, корпус до 18 × 6 × 12 мм |
| Деталі низької напруги, паяються в дроти | резистори **10 кОм, 12 кОм, 1 кОм** (0,25 Вт), конденсатор 100 нФ, світлодіод 3 мм |
| Клеми IN і PUMP | 2 × гвинтова колодка на 2 полюси, **2,5 мм², крок 8 мм**, ≈ 16 × 16,2 × 15 мм, 450 В 24 А (відрізок поліпропіленової колодки, Phoenix EC 2,5 або аналог) |
| Вузол N | **WAGO 221-413** (3 дроти, до 4 мм²), справжня |
| Наконечники | втулкові 0,75 мм² (10 шт.) і **подвійні TWIN 2×0,75 мм²** (10 шт.), 8 мм, із запасом на пробу: Phoenix AI-TWIN 2×0,75-8 або аналог |
| Кліщі | для втулкових наконечників 0,14–6 мм² (DIN 46228) **з підтримкою TWIN**: Phoenix CRIMPFOX 6T або звичайні квадратні/шестигранні |
| Дріт мережевий | **силікон 0,75 мм², 300/500 В, 180 °C (SiF), Ø ≤ 2,4 мм**, ≈ 1 м |
| Дріт низької напруги | готові дроти Dupont «мама–мама», 20 см, 0,14–0,25 мм², Ø ≤ 1,3 мм, ≈ 15 шт. (половину розрізають) |
| Термоусадка | з клеєм, **≥ 105 °C, 600 В**: Ø3 і Ø6 мм на місця 230 В (2 шари); тонка Ø1,5, 2,5 і 4 мм — на 10 паяних місць низької напруги й голі виводи |
| Стяжки | ≤ 2,5 мм, ≈ 25 шт. |
| Вставки й гвинти | **латунні вставки M3 heat-set**, 3 шт., **Ø4,2 × 4 мм**; гвинти **M3×6**, 3 шт. |
| Зумер (**необов'язково**) | пасивний, з N-MOSFET, зовні корпуса: див. [assembly-m.md](./assembly-m.md) |
| Філамент | **ASA** ≈ 120 г для основи, стінки, лотка й кришки; PETG — лише для засувки й шаблону |

#### Друк

Надрукуйте 6 файлів `*_m.stl` з [`output/m/`](../hardware/enclosure/output/m/), **без підтримок**.

- Основа, стінка, лоток і кришка — обов'язково **ASA** (HDT ≥ 93 °C, наприклад Prusament ASA): біля радіатора ≈ 80 °C при
  +45 °C навколо корпусу, а PETG годиться лише до 70 °C. Стінка й лоток ізолюють 230 В від низької напруги. Для ASA потрібен закритий принтер.
  PLA не підходить: розм'якшується при ~55–60 °C.
- Стінки між мережею й низькою напругою: **≥ 1,2 мм, 3 периметри**. Не зменшуйте цього в слайсері.
- **Не заклеюйте й не закривайте вентиляційні щілини** (2 мм).

Як складати: [assembly-m.md](./assembly-m.md).

### Варіант F: друкована плата

Ви замовляєте в JLCPCB одну повністю зібрану панель 100×84 мм і руками розламуєте її на дві плати.

#### Файли для завантаження

| Файл | Куди |
|------|-------|
| [`pump_f_gerber.zip`](../hardware/kicad/f/production/pump_f_gerber.zip) | сторінка замовлення плати (Gerber + свердління) |
| [`bom.csv`](../hardware/kicad/f/production/bom.csv) | PCB Assembly → BOM |
| [`cpl.csv`](../hardware/kicad/f/production/cpl.csv) | PCB Assembly → CPL |

#### Налаштування замовлення

| Поле | Значення |
|------|----------|
| Layers / Dimensions | 2 / 100 × 84 мм |
| PCB Qty | 5 (найменше) |
| Different Design | **2**: на панелі дві різні плати; за це можлива доплата |
| Delivery Format | як у файлі (панель уже намальована, рейки не додавати) |
| Thickness / Copper | 1,6 мм / **1 oz** |
| Material | FR-4, **TG155**, якщо пропонують |
| PCB Assembly | **Economic**, Top Side, 2 шт. (найменше) |
| Confirm Parts Placement | **так** (yes) |

Вставте в замовлення цей коментар:

> Panel of two boards joined by mouse-bite tabs. Deliver as one piece, do not depanel. Assemble the through-hole parts too.
> Trim leads to max 1.5 mm. C3 and C10 are polarised tantalum capacitors: the + (band) side must be on pad 1.
> Please check their polarity and confirm in writing before production.

Перед замовленням перевірте, що всі деталі з BOM є в наявності.

#### Перед оплатою: перевірте картинку розміщення

Деякі кути повороту в `cpl.csv` не можна було перевірити без справжнього замовлення. Порівняйте картинку JLCPCB з
[нашим рендером](../hardware/kicad/f/renders/panel_top.png) і відмітьте кожен рядок:

| Деталі | Що має збігтися |
|--------|-----------------|
| ⚠️ ☐ **C3, C10 — ПЕРШИМИ** (танталові; навпаки вони **вибухають**) | смужка «+» — на площадці **1**: у C3 (плюс — V_RAW) і в C10 (плюс — +5V) вона **внизу**, як на рендері. C10 на рендері не підписаний: це жовта деталь біля USB-C. Їхній кут у `cpl.csv` **не перевірений** (0° або 180°) |
| ☐ U2, U3, U4, U5, U6, U7, U8 | крапка або ключ — біля першого виводу |
| ☐ U10 (ESP32) | антена — до зовнішнього краю плати, не всередину |
| ☐ Q1 (симістор) | широкий таб — на великому мідному полі, три ноги — на своїх площадках |
| ☐ Q2, Q3 | одна ніжка з одного боку, дві — з другого, як на рендері |
| ☐ D1, D2, D3, D4, D5, D6 | смужка (катод) — з того ж боку, що на рендері |
| ☐ J1, J2, J6, J7, J8, J9, J10, J11 (клеми WAGO) | отвір для дроту — **праворуч** (на картинці панелі) |
| ☐ J3 (USB) | рот — назовні, за край плати; перевірте **положення** на площадках, не лише кут |
| ☐ J4, J5 (шлейф) | виріз-ключ — з того ж боку, що на рендері |
| ☐ BZ1 (зумер) | «+» — на площадці **1** (позначка «+» на платі), зрізаний кут — навпроти, як на рендері; кут у `cpl.csv` не перевірений |
| ☐ PS1 (блок живлення) | кут і **положення**: усі п'ять виводів потрапляють в отвори |
| ☐ RV1 (варистор) | **положення**: обидва виводи в отворах, диск не лежить на сусідах |

**Якщо на картинці не видно смужки «+» у C3 чи C10**, напишіть інженеру JLCPCB: *"Please confirm
that the positive (band) side of C3 and C10 (C8024) is on pad 1."* **Не платіть, доки не отримаєте письмову відповідь.**

Якщо щось повернуто чи зсунуто, виправте прямо на сторінці. Якщо сумніваєтеся, напишіть про це в коментарі
до замовлення й попросіть інженера JLCPCB перевірити.

#### Ціна

Збирання 2 панелей — **≈ $73–75** (ставки JLCPCB, грудень 2026). Самі плати, деталі, доставка, податки й можлива доплата
за дві різні плати **сюди не входять**: точну суму видно в кошику. Якщо JLCPCB переведе замовлення на Standard PCBA, збирання коштуватиме приблизно $178–180.

#### Купити окремо

| Що | Параметри |
|----|-----------|
| Запобіжник | **T5 А, 5×20 мм**, повільний (Littelfuse 0215005.MXP, LCSC C142718) |
| Шлейф | 2×5, крок **1,27 мм**, роз'єми IDC «мама» з обох боків, прямий (1:1), **≈ 130 мм** |
| Дріт мережевий | лише **дуже м'який (тонкожильний)** силікон, **0,75 мм², 300/500 В**, −60…+180 °C, зовнішній діаметр до 2,4 мм; має згинатися з радіусом 2,1 мм. **Не ПВХ, без наконечників.** ≈ 0,5 м коричневого і 0,5 м синього |
| Клеми корпусу (**до друку**) | **E.NEXT e.tc.stand.12.10 (s016003)**, 400 В 10 А, планка на 12 полюсів; від неї відрізають 2 × 2 полюси ([vencon.ua](https://vencon.ua), 41 грн у грудні 2026). Заміна: RS PRO 703-3833, 400 В, крок 8 мм, з надрукованою вкладкою `spacer_f.stl` × 2. Спершу купіть і поміряйте: таблиця в [assembly-f.md](./assembly-f.md) |
| Вставки (**до друку**) | 3 латунні heat-set M3, **зовнішній Ø4,2 мм, довжина 4 мм** (отвори в моделі Ø4,0 × 5 мм) |
| Гвинти, стяжки | M3×6 з циліндричною головкою, 1 шт. (плата); **M3×6 з потайною головкою**, 2 шт. (кришка; M3×8 задовгі); 4 стяжки 2,5 мм |
| Світловод | прозорий пруток PMMA Ø3 мм, 10 мм |
| Заглушка, лак | силіконова заглушка USB-C; захисний лак |
| Захист у боксі | **автомат 6 А (B6 або C6)** перед контролером і УЗО 30 мА |
| Філамент | **ASA для основи**, PETG для решти; разом ≈ 100 г. Якщо в боксі буває понад +50 °C, друкуйте все з ASA |
| Запасна антена | лише якщо Wi-Fi виявиться слабким: замовте модуль **ESP32-C3-WROOM-02U** і антену U.FL |

Надрукуйте 6 деталей `*_f.stl` з [`output/f/`](../hardware/enclosure/output/f/) без підтримок (`spacer_f.stl` — лише для клем RS PRO).
Друк і складання: [assembly-f.md](./assembly-f.md).
