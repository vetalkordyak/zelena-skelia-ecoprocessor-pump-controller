# Assembly, variant H / Складання варіанта H

[English](#english) | [Українська](#українська)

![Boards, modules and 230 V wires inside the case / Плати, модулі й дроти 230 В у корпусі](../hardware/3d-view/img/h-wires.png)

## English

Variant H is two small printed circuit boards that you solder yourself, plus ready-made modules, in a **3-module** DIN case (52.5 mm).
All parts are through-hole: an ordinary soldering iron is enough.

> **Danger: 230 V.** The mains board, the dimmer **with its heatsink**, the ACS712 and the power supply are live. Work only with the mains
> plug out. Leave the mains part to a qualified electrician. You are responsible for your own build (see the licence section in the [README](../README.md)).

> ⚠️ **Not built yet.** The boards and the case are checked on models only. Module sizes were taken from shop pages and photos. Print the
> case as a trial, fit everything **without mains**, and do not power it with 230 V until all of section 5 passes.

Parts with links: [README, section 1](../README.md#1-components). Ordering the boards: [`ordering.md`](./ordering.md#variant-h-two-boards-and-ready-made-modules).
3D view: [case](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#h),
[boards and wires](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#hb).

### 1. Check the parts before you order the boards

Print [`print_1to1.pdf`](../hardware/kicad/h/print_1to1.pdf) (in Ukrainian) at **100 %**, check the 100 mm ruler, and put every module on its outline.
Order the boards only when all of them match.

- **ACS712:** the pins must be in the order **GND, OUT, 5V** as printed on the board. Some clones are mirrored: they do not fit.
- **M402.1-5V** (or HLK-PM01): **5V +** and **GND −** on the module must match the board.
- **SuperMini:** USB-C points the same way as `USB >` on the board.

### 2. Solder the boards

| Mains board, top | Logic board, top |
|---|---|
| ![Mains board, top](../hardware/kicad/h/renders/power-top.png) | ![Logic board, top](../hardware/kicad/h/renders/logic-top.png) |

The resistors have no numbers on the boards. Look at the part side, turned as in the pictures:

| Board | Place | Value |
|---|---|---|
| Mains | group of three at the top, from top to bottom | **10 kΩ, 10 kΩ, 100 kΩ** |
| Mains | three next to the fuse and the terminal | **100 kΩ** each |
| Logic | group of four, from top to bottom | **10 kΩ, 100 Ω, 470 Ω, 100 kΩ** |

1. Low parts first: resistors, then 2 × PC817 (the dot on the body goes to the **square** pad), the fuse, the terminal, the LED (short leg to the
   square pad), the 100 µF capacitor (long leg to **+**).
2. **ACS712:** remove its screw terminal. Solder two stiff copper wires (at least 0.75 mm²) in its place and put them through the two long slots. The three pins go down
   into GND, OUT, 5V.
3. Solder the SuperMini on its pins and the power supply. Check every polarity again.
4. **[Varistor 14D431K](https://www.aliexpress.com/item/1005006584905486.html)** (place RV1) protects from voltage surges. The controller works without it; you can solder it in later.

### 3. Wires

**Ribbon cable:** cut off the connectors and solder wire 1 to pad 1 and so on, on both boards. Wire 1 is red.

| Wire | Marking | Signal |
|---|---|---|
| 1, 10 | 5V | 5 V |
| 2 | ZC | zero cross |
| 4 | M1 | dimmer control |
| 9 | ADC | current sensor |
| 3, 5, 6, 7, 8 | G | ground |

**Other wires:**

| From | To | Wire |
|---|---|---|
| mains board **L** | logic board **L** | 230 V, 0.75 mm² |
| mains board **N** | logic board **N** | 230 V, 0.75 mm² |
| mains board **dimmer L** (the slot at the board edge) | dimmer input L | 230 V, 0.75 mm² |
| mains board **dimmer N** | dimmer input N | 230 V, 0.75 mm² |
| mains board **Vcc, M1, Gnd** | dimmer Vcc, M1, Gnd | thin |
| logic board **VCC, IO, GND** | buzzer VCC, I/O, GND | thin |

- **Do not connect M2 of the dimmer:** it reports only every second zero cross; the board has its own detector.
- The pump goes to the **output terminals of the dimmer**. The mains wires go **from above**, straight into the green terminal on the mains board.
- **The case has no earth terminal.** Join the earth wires (PE) of the mains cable and the pump in the DIN box, past the controller.

### 4. Case

Print from [`hardware/enclosure/output/h/`](../hardware/enclosure/output/h/): layer 0.2 mm, 4 perimeters, infill 30–40 %. The files are already turned the right way.

| File | Part | Supports |
|---|---|---|
| `base_h.stl` | base | no |
| `cover_h.stl` | side cover | no |
| `deck_h.stl` | screen under the power supply | **yes, only under the shelf** |
| `buzzer_h.stl` | buzzer holder | no |
| `shutter_h.stl` | shutter of the dimmer terminals | no |
| `latch_h.stl` | rail latch | no |

The heatsink may reach about 85 °C. Print the base and the cover from **ASA** (PETG softens from about 75–80 °C and is fine only for a trial fit). Never PLA.

Screws, straight into the plastic: countersunk **M3×8**, 1 pc (cover, bottom); **M3×6**, 1 pc (cover, top; not longer than 6 mm); **M3×6**, 2 pcs (buzzer holder).
One more M3 for the heatsink.

1. **Flash the SuperMini over USB first** ([`first-start.md`](./first-start.md), steps 1 and 2): the case has no USB opening on purpose. Later updates go over Wi-Fi.
2. Shorten the soldered leads on the back of the dimmer to 1.8 mm.
3. Insert the rail latch from the rail side and slide it down.
4. Put a cable tie (up to 2.5 mm wide) through the two slots in the top wall, between the mains holes: it will not go in later.
   Mains board: tilt it, put in the front edge (with the ACS712), then lower the back edge until both clips snap.
5. Snap the buzzer into its holder and fasten the holder to the front wall with two screws.
6. Fix the heatsink to the triac with **thermal paste**. Put 1 mm silicone thermal pad strips between the heatsink and the plastic ribs (2 on the base, 2 on the cover):
   metal must not touch plastic. Lower the dimmer into its two grooves.
7. Put in the screen, legs on the mains board.
8. Bring the pump wires in from below, tighten the dimmer terminals through the front window, fix with a cable tie and lower the shutter.
9. Fold the ribbon in front of the screen, away from the power supply and the heatsink. Lower the logic board, parts down.
10. Close the cover: its wall goes between the heatsink and the logic board. Check that the ribbon is not trapped.
11. **Mains wires, with the case closed:** put them in from above, **L at the front, N at the back** (marked on the top). Tighten both screws with a thin screwdriver
    (shaft up to 3 mm) through the two holes in the cover, pull on each wire, tighten the cable tie. Only then put the controller on the rail: the next device hides these holes.
    To disconnect mains later, turn the breaker off, take the controller off the rail and use the same holes.

**Never switch on without the shutter or the cover.**

### 5. Before the first power-up

1. Check all wires with a multimeter against the tables above. There must be no short between L and N.
2. **Insulation tester, 500 V DC**, everything disconnected: join mains L, N and both dimmer outputs; separately join 5V, 3V3 and GND. Mains ↔ low voltage must be **over 10 MΩ**.
3. Supply through a **6 A breaker and a 30 mA RCD**. USB stays unplugged.
4. Do [`first-start.md`](./first-start.md) from step 3: **first a lamp, then the pump**.
5. After 30 minutes at 100 %, turn mains off and check that no plastic near the heatsink has softened.

Keep the box in the shade and the slots open. The M402.1-5V is rated up to **+60 °C**; with +45 °C around the case and full load it is about 61 °C inside, so there is **no margin**.

## Українська

Варіант H — дві невеликі друковані плати, які ви паяєте самі, і готові модулі в DIN-корпусі на **3 модулі** (52,5 мм).
Усі деталі вивідні: досить звичайного паяльника.

> **Небезпечно: 230 В.** Плата 230 В, димер **разом із радіатором**, ACS712 і блок живлення — під напругою мережі. Працюйте лише при вийнятій
> вилці. Силову частину довірте кваліфікованому електрику. За свою збірку відповідаєте ви (див. розділ про ліцензію в [README](../README_uk.md)).

> ⚠️ **Ще не зібрано.** Плати й корпус перевірено лише на моделях. Розміри модулів узято зі сторінок магазинів і фото. Надрукуйте корпус
> для проби, приміряйте все **без мережі** й не подавайте 230 В, доки не пройдено весь розділ 5.

Деталі з посиланнями: [README, розділ 1](../README_uk.md#1-компоненти). Замовлення плат: [`ordering.md`](./ordering.md#варіант-h-дві-плати-й-готові-модулі).
3D-вигляд: [корпус](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#h),
[плати й дроти](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#hb).

### 1. Приміряйте деталі до замовлення плат

Надрукуйте [`print_1to1.pdf`](../hardware/kicad/h/print_1to1.pdf) у масштабі **100 %**, перевірте лінійку 100 мм і прикладіть кожен модуль до свого контуру.
Плати замовляйте лише тоді, коли все збіглося.

- **ACS712:** виводи мають іти в порядку **GND, OUT, 5V**, як підписано на платі. Деякі клони дзеркальні: вони не підходять.
- **M402.1-5V** (або HLK-PM01): **5V +** і **GND −** на модулі мають збігатися з платою.
- **SuperMini:** USB-C дивиться туди ж, куди напис `USB >` на платі.

### 2. Спаяйте плати

| Плата 230 В, зверху | Плата логіки, зверху |
|---|---|
| ![Плата 230 В, зверху](../hardware/kicad/h/renders/power-top.png) | ![Плата логіки, зверху](../hardware/kicad/h/renders/logic-top.png) |

Резистори на платах не пронумеровані. Дивіться з боку деталей, плата повернута як на зображеннях:

| Плата | Місце | Номінал |
|---|---|---|
| 230 В | трійка вгорі, зверху вниз | **10 кОм, 10 кОм, 100 кОм** |
| 230 В | три біля запобіжника й клеми | **100 кОм** кожен |
| логіки | четвірка, зверху вниз | **10 кОм, 100 Ом, 470 Ом, 100 кОм** |

1. Спершу низькі деталі: резистори, далі 2 × PC817 (крапка на корпусі — до **квадратної** площадки), запобіжник, клема, світлодіод (коротка ніжка — до
   квадратної площадки), конденсатор 100 мкФ (довга ніжка — до **+**).
2. **ACS712:** випаяйте його гвинтову клему. На її місце впаяйте два жорсткі мідні дроти (не тонші за 0,75 мм²) і заведіть їх у два довгі отвори. Три штирі йдуть униз
   у GND, OUT, 5V.
3. Впаяйте SuperMini на штирях і блок живлення. Ще раз перевірте всі полярності.
4. **[Варистор 14D431K](https://www.aliexpress.com/item/1005006584905486.html)** (місце RV1) захищає від стрибків напруги. Контролер працює й без нього; можна впаяти пізніше.

### 3. Дроти

**Шлейф:** відріжте роз'єми й припаяйте жилу 1 до площадки 1 і так далі на обох платах. Жила 1 — червона.

| Жила | Напис | Сигнал |
|---|---|---|
| 1, 10 | 5V | 5 В |
| 2 | ZC | нуль мережі |
| 4 | M1 | керування димером |
| 9 | ADC | датчик струму |
| 3, 5, 6, 7, 8 | G | земля |

**Решта дротів:**

| Звідки | Куди | Дріт |
|---|---|---|
| плата 230 В, **L** | плата логіки, **L** | 230 В, 0,75 мм² |
| плата 230 В, **N** | плата логіки, **N** | 230 В, 0,75 мм² |
| плата 230 В, **dimmer L** (отвір біля краю плати) | вхід L димера | 230 В, 0,75 мм² |
| плата 230 В, **dimmer N** | вхід N димера | 230 В, 0,75 мм² |
| плата 230 В, **Vcc, M1, Gnd** | Vcc, M1, Gnd димера | тонкі |
| плата логіки, **VCC, IO, GND** | VCC, I/O, GND бузера | тонкі |

- **M2 димера не під'єднуйте:** він показує лише кожен другий нуль мережі; на платі є свій детектор.
- Насос іде у **вихідні клеми димера**. Дроти мережі заходять **зверху**, прямо в зелену клему на платі 230 В.
- **Клеми заземлення в корпусі немає.** Дроти заземлення (PE) мережі й насоса з'єднайте в DIN-боксі, повз контролер.

### 4. Корпус

Друкуйте з [`hardware/enclosure/output/h/`](../hardware/enclosure/output/h/): шар 0,2 мм, 4 периметри, заповнення 30–40 %. Файли вже повернуті як треба.

| Файл | Деталь | Підпори |
|---|---|---|
| `base_h.stl` | основа | ні |
| `cover_h.stl` | бічна кришка | ні |
| `deck_h.stl` | екран під блоком живлення | **так, лише під полицею** |
| `buzzer_h.stl` | тримач бузера | ні |
| `shutter_h.stl` | заслінка клем димера | ні |
| `latch_h.stl` | защіпка рейки | ні |

Радіатор може нагріватися приблизно до 85 °C. Основу й кришку друкуйте з **ASA** (PETG м'якне приблизно від 75–80 °C і годиться лише для примірки). PLA не можна.

Гвинти вкручуються прямо в пластик: потай **M3×8**, 1 шт. (кришка знизу); **M3×6**, 1 шт. (кришка зверху, не довший за 6 мм); **M3×6**, 2 шт. (тримач бузера).
Ще один M3 — для радіатора.

1. **Спершу прошийте SuperMini по USB** ([`first-start.md`](./first-start.md), кроки 1 і 2): отвору під USB в корпусі немає навмисно. Наступні оновлення — по Wi-Fi.
2. Паяні виводи на звороті димера вкоротіть до 1,8 мм.
3. Вставте защіпку рейки з боку рейки й посуньте вниз.
4. Протягніть стяжку (до 2,5 мм завширшки) крізь два прорізи у верхній стінці, між отворами мережі: потім її не заведете.
   Плата 230 В: нахиліть, заведіть передній край (з ACS712), тоді опустіть задній до клацання двох защіпок.
5. Бузер защепніть у тримач, тримач прикрутіть до передньої стінки двома гвинтами.
6. Радіатор прикрутіть до симістора на **термопасту**. Між радіатором і пластиковими ребрами покладіть смужки термопрокладки 1 мм (2 на основі, 2 на кришці):
   метал не має торкатися пластику. Опустіть димер у два пази.
7. Поставте екран ніжками на плату 230 В.
8. Дроти насоса заведіть знизу, затягніть клеми димера крізь вікно спереду, закріпіть стяжкою й опустіть заслінку.
9. Шлейф складіть перед екраном, подалі від блока живлення й радіатора. Опустіть плату логіки деталями вниз.
10. Закрийте кришку: її стінка стає між радіатором і платою логіки. Перевірте, що шлейф не затиснуло.
11. **Дроти мережі — при закритому корпусі:** заведіть їх зверху, **L спереду, N ззаду** (підписано на верхній стінці). Затягніть обидва гвинти тонкою викруткою
    (стрижень до 3 мм) крізь два отвори в кришці, посмикайте кожен дріт, затягніть стяжку. Лише тоді ставте контролер на рейку: сусідній пристрій закриє ці отвори.
    Щоб від'єднати мережу пізніше, вимкніть автомат, зніміть контролер з рейки й скористайтеся тими самими отворами.

**Без заслінки або кришки не вмикайте.**

### 5. Перед першим увімкненням

1. Продзвоніть усі дроти за таблицями вище. Замикання між L і N бути не повинно.
2. **Мегаомметр, 500 В постійного струму**, все від'єднано: з'єднайте разом L, N мережі й обидва виходи димера; окремо з'єднайте 5V, 3V3 і GND. Мережа ↔ низька напруга — **понад 10 МОм**.
3. Живлення — через **автомат 6 А і УЗО 30 мА**. USB від'єднано.
4. Виконайте [`first-start.md`](./first-start.md) від кроку 3: **спершу лампа, потім насос**.
5. Після 30 хвилин на 100 % вимкніть мережу й перевірте, що пластик біля радіатора не розм'як.

Бокс тримайте в тіні, щілини — відкритими. M402.1-5V розрахований до **+60 °C**; коли навколо корпусу +45 °C і повне навантаження, усередині близько 61 °C, тож **запасу немає**.
