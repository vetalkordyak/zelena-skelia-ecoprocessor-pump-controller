# Assembling variant F / Складання варіанта F

[English](#english) · [Українська](#українська)

## English

Variant F is a printed circuit board (PCB) that JLCPCB assembles completely: **no soldering of the board**.
It arrives as one panel. You snap it into two boards and stack them in a 3D-printed DIN case,
**52.5 mm wide (3 modules)**. What to order: [ordering.md](./ordering.md).
3D view of the case: [hardware/3d-view](../hardware/3d-view/README.md).

> **Danger: 230 V.** The whole power part of the board (triac, shunt, BL0942, fuse, terminals) is at mains
> voltage and has **no protection against touch**. Do not touch the board while the plug is in the socket.
> Leave this work to a qualified electrician.

The wires and the order of steps were checked on the 3D model; nobody has built the real case yet.
Try every part for fit before you cut or tighten anything.

### 1. Check the board on arrival

Keep the T5 A 5×20 fuse **out** for now. No power, no USB.

1. Look the board over. All parts are in place compared with
   [`cpl.csv`](../hardware/kicad/f/production/cpl.csv) and [`bom.csv`](../hardware/kicad/f/production/bom.csv);
   nothing is shifted or standing on end, there are no solder bridges. Check the polarity of diodes, optocouplers and capacitors.
2. Continuity check: no short between L and N (after the fuse); no connection between mains and low voltage.
3. **500 V megohmmeter**, mains ↔ low voltage: tie L, N and **both contacts of the fuse holder** together
   (without the fuse, the part behind it is not tested otherwise). Expect "infinity" / > 10 MΩ.
   If it is lower, do not power the board.
4. Check that there is no short between +5V and GND: the resistance must not be zero.
   The "+5V" and "GND" labels on the back belong to the pin **above** the text.

### 2. Snap the panel and cut the wires

Mains disconnected. Keep the order: snap, lacquer (section 3), then build the case (section 4).

1. **Snap the panel** along the two tabs with holes. Lay it parts **up**, hold both boards right at
   the tabs and bend the outer edges **down**, away from the parts. **Do not fold it towards the parts:** PS1 and C2
   face each other across the gap and will collide. Do not hold it by the parts. File the tab remains smooth and wipe off the dust.
2. **Cut six wires**: 0.75 mm², outer diameter up to 2.4 mm, **only very soft (fine-stranded)
   silicone, 180 °C, 300/500 V**. The case has bends of 2.1 mm radius, stiff wire will not fit. **No PVC:** the L PSU wire
   passes 1.1 mm from the triac, which heats up to ≈ 100 °C and more. The lengths include
   the stripped ends. Try each wire in place first, shorten it only then.

   | Wire | Colour | From → to | Length | Strip |
   |---|---|---|---|---|
   | L IN | brown | J1 → upper terminal L | 41 mm | 8 / 6 mm |
   | N IN | blue | J2 → upper terminal N | 54 mm | 8 / 6 mm |
   | L PUMP | brown | J6 → lower terminal L | 43 mm | 8 / 6 mm |
   | N PUMP | blue | J7 → lower terminal N | 82 mm | 8 / 6 mm |
   | L PSU | brown | J8 → J10 | 62 mm | 8 / 8 mm |
   | N PSU | blue | J9 → J11 | 103 mm | 8 / 8 mm |

3. White WAGO terminals: no ferrule. Press the button with a thin screwdriver, push the wire in fully,
   release and **pull**: the wire must hold.

### 3. Lacquer

The box stands outdoors, so a **protective (conformal) lacquer** against condensation is recommended. Apply it to a **clean, dry board**
in a ventilated place.

**Cover with masking tape first:** the white WAGO terminals, the ribbon connectors, USB-C, the fuse holder,
the BOOT button and the LED. The fuse must not be lacquered either. Also keep the **ESP32-C3-WROOM-02 antenna and the area around it** free of lacquer:
it detunes the antenna. Let it dry as the lacquer maker says, then remove the tape.

### 4. Case

#### Buy and measure before printing

- **M3 brass heat-set inserts: outer diameter 4.2 mm, length 4 mm**, 3 pcs. The holes in the model are
  Ø4.0 mm, 5 mm deep.
- **E.NEXT s016003 terminal strip.** The model uses sizes from a photo and a shop description, so
  measure yours with a caliper:

  | What to measure | In the model | Fits |
  |---|---|---|
  | Pitch between poles | 10.4 mm | 10.0–10.8 mm |
  | Height from the foot to the top of the screw posts | 15.0 mm | 14.5–15.0 mm |
  | Length along the wire | 20 mm | up to 20.2 mm |
  | Centre of the wire hole above the foot | 4.3 mm | 3.5–5.1 mm |
  | Distance between the two rows of screws | 10.4–10.8 mm | 8–11.5 mm |

If your inserts or strip differ, **do not print yet**. Edit the model
([`enclosure_f.FCStd`](../hardware/enclosure/output/f/enclosure_f.FCStd) or
[`enclosure_f.step`](../hardware/enclosure/output/f/enclosure_f.step)) and export new STL files, or choose parts that fit: for the strip
this can be the RS PRO 703-3833 with the printed spacers.

**Trial print.** In the slicer, cut only one shoulder with the terminal holes (full height) out of `base_f.stl` and print it with
`tray_in_f.stl`. Try 2 poles, a screwdriver and a wire. Print the rest only after that.

#### Printing

| Part | File | Position on the bed |
|---|---|---|
| Base | [`base_f.stl`](../hardware/enclosure/output/f/base_f.stl) | side wall down |
| Cover | [`cover_f.stl`](../hardware/enclosure/output/f/cover_f.stl) | outer side down |
| Deck between the boards | [`deck_f.stl`](../hardware/enclosure/output/f/deck_f.stl) | flat |
| Upper terminal tray | [`tray_in_f.stl`](../hardware/enclosure/output/f/tray_in_f.stl) | end face down |
| Lower terminal tray | [`tray_out_f.stl`](../hardware/enclosure/output/f/tray_out_f.stl) | end face down |
| Rail latch | [`latch_f.stl`](../hardware/enclosure/output/f/latch_f.stl) | as in the file |
| Spacer, 2 pcs, only for RS PRO terminals | [`spacer_f.stl`](../hardware/enclosure/output/f/spacer_f.stl) | as in the file |

The files are already turned the right way. **No supports**, 0.4 nozzle, 0.2 layer, **≥ 3 perimeters**. Material:

- **Base: ASA.** The wall behind the triac reaches ≈ 67–70 °C with +45 °C in the box and ≈ 83 °C with +60 °C;
  PETG softens from ≈ 70 °C.
- **The rest: PETG**, if the box never gets hotter than **+50 °C**. If it does, print everything in ASA.
- PLA is not allowed.

![Exploded view of the case](../hardware/3d-view/img/f-explode.png)

More pictures: [outside](../hardware/3d-view/img/f-closed.png), [inside](../hardware/3d-view/img/f-open.png).

#### Assembly

The base lies on the table on its side wall, open side towards you. Mains is disconnected.

1. **Inserts.** Melt in the three M3 inserts with a soldering iron (220–250 °C, flush with the surface): one in the bottom
   (board screw), two in the tall posts at the back wall (cover). Put the rail latch into its groove.
2. **Light guide:** clear rod Ø3 mm, 8 mm long. Cut the inner end at 45°, with the cut facing the board with the LED.
   Push it in from the front, flush with the panel; friction holds it. If it is too tight, open the hole with a 3 mm drill.
3. **Wires into the power board:** all six (J1, J2, J6, J7, J8, J9) and the **ribbon** (≈ 130 mm) into J4;
   its key prevents wrong insertion. The names are printed near the terminals. Bend **L PSU (J8)** up, away from the board, right after the terminal:
   it **must not lie on the triac** Q1 (the black part next to it).
4. **Power board**, parts towards you: slide the front and lower edges under the two lips, lower it and fix it with
   **one M3×6 screw** in the corner. This screw is **live** when mains is on; it cannot be seen or reached from outside.
   Check that L PSU is not pressed against the triac.
5. **Deck.** Tie N PUMP and N PSU to its underside with two 2.5 mm cable ties through the pairs of holes (tie heads
   below). Lead the other wires and the ribbon out through the windows. Slide the tongue into the groove of the back wall and lower the front edge.
   Varistor RV1 must go under its cap. Look from the side once more: L PSU passes above the triac and does not touch it.
   **Never switch on mains without the deck:** it separates 230 V from the USB board.
6. **Terminals.** Cut two pieces of 2 poles off the E.NEXT strip. Put them into the trays and lower the trays into place:
   the ear lies on the deck, the screws face forward. Insert the inner wires and tighten them **through the front
   holes**: first L (lower row), then N. Upper terminals: L IN, N IN. Lower terminals: L PUMP, N PUMP. Pull every wire.
7. **T5 A 5×20 fuse:** in the deck window, remove the holder cap, insert the fuse, close the cap. Do not connect mains
   until section 6.
8. **USB board**, parts **down**, USB forward: first L PSU → J10, N PSU → J11 and the ribbon → J5 (hold the board on edge
   next to the case), then lay it on the posts. The ribbon runs along the back wall, behind the white screen of the deck, **not near the mains wires**.
9. **Cover:** hook it in at the front, lower it, fix it with two **countersunk M3×6** screws. **Not M3×8:** they hit the bottom of the hole and do
   not press the cover down. The cover itself holds the USB board and the terminals. If it does not
   sit, do not force it: a wire is pinched somewhere.

#### Insulation check after assembly

Mandatory before the first power-on: a wire may have been pinched or damaged.

1. Mains, the **pump** and the USB cable are disconnected.
2. Tie the four case terminals together: **L IN, N IN, L PUMP, N PUMP**.
3. **500 V megohmmeter**: one probe on these four terminals, the other on the **metal shell of the USB-C connector** (GND of the board).
4. The result must be **> 10 MΩ**. If it is lower, do not power on; open the case and find the cause.
5. Remove the link from the terminals.

Repeat this check every time the case has been open.

### 5. First flashing over USB

1. **Mains off, plug out.** The board is powered from USB-C only.
2. Prepare ESPHome and `secrets.yaml` ([README](../README.md), section 5.1), then run:
   ```bash
   .venv-esphome/bin/esphome run pump_controller_f.yaml
   ```
   No buttons are needed and the case can stay closed. If the port does not appear because of broken firmware: disconnect USB, open
   the case, hold **BOOT**, connect USB, release BOOT. After that, repeat the insulation check.
3. In the log: `ac_dimmer` (GPIO10, GPIO3, `Method: leading`, `Interrupt Type: rising`), no
   `Failed to create GPTimer` error, Wi-Fi connected.
4. Later updates go over Wi-Fi (OTA).

### 6. First start with a lamp

**The firmware has not run on real hardware yet.** Follow [first-start.md](./first-start.md) in full before you connect the pump.
Mains is connected here **for the first time**.

- The insulation check is passed and the T5 A fuse is in place; otherwise do not power on.
- Use an extension lead with a 6 A breaker and a 30 mA RCD. The load is a 60–100 W incandescent lamp.
- **USB is disconnected while mains is on.** Logs and updates go over Wi-Fi.
- Check the levels 0/25/50/75/100 %, the current reading against a clamp meter (adjust `*_reference` if needed)
  and Wi-Fi with the case closed. BL0942 shows voltage and current only with mains on.
- The pump comes only after all of this.

### 7. Installing in the box

Switch the breaker off before connecting the wires.

- The box stands in the shade. In front of the controller: a **6 A breaker** (B6 or C6) and a 30 mA RCD. PE goes through the box's PE bar.
- Mains at the **top**, pump at the **bottom**; L and N are marked on the shoulders. Wire up to 3.5 mm outside goes straight into the
  terminal; the screws are tightened from the front with the case closed. Fix each pair with a cable tie through the slots near the holes.
- **Leave ≥ 9 mm free to the left of the case** (half a module): that wall is hot. A breaker standing right against it
  would heat up to ≈ 76 °C already at +45 °C.
- **Do not cover the ventilation slots** at the top and bottom.
- USB-C: **switch the breaker off** before you plug in. The rest of the time keep a silicone plug in the port. **Do not put tools into the
  port or the buzzer slots**: a thin tool at an angle can reach 230 V at J10/J11, about 50 mm deep.

### Replacing the fuse

1. Switch the breaker off, disconnect the outer wires, take the case off the rail.
2. Undo the two cover screws, lift the USB board together with its wires and ribbon and move it aside.
3. In the deck window, remove the holder cap, fit a new **T5 A 5×20** fuse and put everything back.
4. Repeat the insulation check.

**After a short circuit**, check the triac before using the device again: it may have failed even though the fuse blew.

## Українська

Варіант F — друкована плата, яку JLCPCB збирає повністю: **паяти плату не треба**.
Вона приходить однією панеллю. Ви розламуєте її на дві плати й ставите їх одна над одною в надрукований на 3D-принтері DIN-корпус
завширшки **52,5 мм (3 модулі)**. Що замовити: [ordering.md](./ordering.md).
3D-перегляд корпусу: [hardware/3d-view](../hardware/3d-view/README.md).

> **Небезпечно: 230 В.** Уся силова частина плати (симістор, шунт, BL0942, запобіжник, клеми) — під напругою
> мережі й **без захисту від дотику**. Не торкайтеся плати, поки вилка в розетці.
> Довірте цю роботу кваліфікованому електрику.

Дроти й порядок кроків перевірені на 3D-моделі; справжнього корпусу ще ніхто не збирав.
Приміряйте кожну деталь, перш ніж щось різати чи затягувати.

### 1. Перевірте плату після отримання

Запобіжник T5 А 5×20 поки **не вставляйте**. Без живлення, без USB.

1. Огляньте плату. Усі деталі на місці порівняно з
   [`cpl.csv`](../hardware/kicad/f/production/cpl.csv) і [`bom.csv`](../hardware/kicad/f/production/bom.csv);
   ніщо не зсунуте й не стоїть сторч, немає перемичок олова. Перевірте полярність діодів, оптопар і конденсаторів.
2. Прозвонка: між L і N (після запобіжника) немає короткого замикання; між мережею й низькою напругою — розрив.
3. **Мегаомметр 500 В**, мережа ↔ низька напруга: з'єднайте разом L, N і **обидва контакти тримача запобіжника**
   (без запобіжника частина плати за ним інакше не перевіриться). Має бути «нескінченність» / > 10 МОм.
   Якщо менше — не вмикайте плату.
4. Перевірте, що між +5V і GND немає короткого замикання: опір не має бути нульовим.
   Написи «+5V» і «GND» на звороті стосуються ніжки **над** написом.

### 2. Розламайте панель і наріжте дроти

Мережа від'єднана. Дотримуйтеся порядку: розламати, покрити лаком (розділ 3), потім складати корпус (розділ 4).

1. **Розламайте панель** по двох перемичках з отворами. Покладіть її деталями **вгору**, тримайте обидві плати біля самих
   перемичок і відгинайте зовнішні краї **вниз**, від деталей. **Не складайте деталями всередину:** PS1 і C2
   стоять один навпроти одного біля щілини й упруться. Не беріться за самі деталі. Зачистіть залишки перемичок напилком і витріть пил.
2. **Відріжте шість дротів**: 0,75 мм², зовнішній діаметр до 2,4 мм, **лише дуже м'який (тонкожильний)
   силікон, 180 °C, 300/500 В**. У корпусі є згини радіусом 2,1 мм, жорсткий дріт не ляже. **ПВХ не можна:** дріт L PSU
   проходить за 1,1 мм від симістора, а той нагрівається до ≈ 100 °C і більше. Довжини вже
   зі зачисткою. Спершу приміряйте кожен дріт і лише тоді вкорочуйте.

   | Дріт | Колір | Звідки → куди | Довжина | Зачистка |
   |---|---|---|---|---|
   | L IN | коричневий | J1 → верхня клема L | 41 мм | 8 / 6 мм |
   | N IN | синій | J2 → верхня клема N | 54 мм | 8 / 6 мм |
   | L PUMP | коричневий | J6 → нижня клема L | 43 мм | 8 / 6 мм |
   | N PUMP | синій | J7 → нижня клема N | 82 мм | 8 / 6 мм |
   | L PSU | коричневий | J8 → J10 | 62 мм | 8 / 8 мм |
   | N PSU | синій | J9 → J11 | 103 мм | 8 / 8 мм |

3. Білі клеми WAGO: без наконечника. Натисніть кнопку тонкою викруткою, вставте дріт до упору,
   відпустіть і **потягніть**: дріт має триматися.

### 3. Лак

Бокс стоїть надворі, тому радимо покрити плату **захисним лаком** від конденсату. Наносьте його на **чисту суху плату**
у провітрюваному місці.

**Спершу заклейте малярною стрічкою:** білі клеми WAGO, роз'єми шлейфа, USB-C, тримач запобіжника,
кнопку BOOT і світлодіод. Сам запобіжник теж не можна покривати лаком. **Антену ESP32-C3-WROOM-02 і ділянку навколо неї** також залиште без лаку:
він зсуває налаштування антени. Дайте висохнути за інструкцією лаку, потім зніміть стрічку.

### 4. Корпус

#### Купіть і поміряйте до друку

- **Латунні вставки M3 (heat-set): зовнішній діаметр 4,2 мм, довжина 4 мм**, 3 шт. Отвори в моделі —
  Ø4,0 мм, глибина 5 мм.
- **Планка клем E.NEXT s016003.** Розміри в моделі взяті з фото й опису магазину, тому
  поміряйте свою штангенциркулем:

  | Що поміряти | У моделі | Підходить |
  |---|---|---|
  | Крок між полюсами | 10,4 мм | 10,0–10,8 мм |
  | Висота від основи до верху гвинтових стовпчиків | 15,0 мм | 14,5–15,0 мм |
  | Довжина вздовж дроту | 20 мм | до 20,2 мм |
  | Центр отвору для дроту над основою | 4,3 мм | 3,5–5,1 мм |
  | Відстань між двома рядами гвинтів | 10,4–10,8 мм | 8–11,5 мм |

Якщо ваші вставки чи планка інші, **поки не друкуйте**. Змініть модель
([`enclosure_f.FCStd`](../hardware/enclosure/output/f/enclosure_f.FCStd) або
[`enclosure_f.step`](../hardware/enclosure/output/f/enclosure_f.step)) і збережіть нові STL або виберіть деталі, що підходять: замість цієї планки
можна взяти RS PRO 703-3833 з надрукованими вкладками.

**Пробний друк.** У слайсері відріжте від `base_f.stl` лише один уступ з отворами для клем (на всю висоту) і надрукуйте його разом з
`tray_in_f.stl`. Приміряйте 2 полюси, викрутку й дріт. Лише потім друкуйте решту.

#### Друк

| Деталь | Файл | Як лежить на столі |
|---|---|---|
| Основа | [`base_f.stl`](../hardware/enclosure/output/f/base_f.stl) | боковою стінкою вниз |
| Кришка | [`cover_f.stl`](../hardware/enclosure/output/f/cover_f.stl) | зовнішнім боком вниз |
| Перегородка між платами | [`deck_f.stl`](../hardware/enclosure/output/f/deck_f.stl) | пласко |
| Лоток верхніх клем | [`tray_in_f.stl`](../hardware/enclosure/output/f/tray_in_f.stl) | торцем вниз |
| Лоток нижніх клем | [`tray_out_f.stl`](../hardware/enclosure/output/f/tray_out_f.stl) | торцем вниз |
| Засувка рейки | [`latch_f.stl`](../hardware/enclosure/output/f/latch_f.stl) | як у файлі |
| Вкладка, 2 шт., лише для клем RS PRO | [`spacer_f.stl`](../hardware/enclosure/output/f/spacer_f.stl) | як у файлі |

Файли вже повернуті як треба. **Без підтримок**, сопло 0,4, шар 0,2, **≥ 3 периметри**. Матеріал:

- **Основа — ASA.** Стінка за симістором нагрівається до ≈ 67–70 °C при +45 °C у боксі й до ≈ 83 °C при +60 °C;
  PETG м'якне з ≈ 70 °C.
- **Решта — PETG**, якщо в боксі не буває понад **+50 °C**. Якщо буває, друкуйте все з ASA.
- PLA не можна.

![Корпус по деталях](../hardware/3d-view/img/f-explode.png)

Ще картинки: [зовні](../hardware/3d-view/img/f-closed.png), [усередині](../hardware/3d-view/img/f-open.png).

#### Складання

Основа лежить на столі боковою стінкою вниз, відкритим боком до вас. Мережа від'єднана.

1. **Вставки.** Вплавте три вставки M3 паяльником (220–250 °C, рівно з поверхнею): одну на дні
   (гвинт плати), дві у високих стовпчиках біля задньої стінки (кришка). Засувку рейки вставте в паз.
2. **Світловод:** прозорий пруток Ø3 мм, довжина 8 мм. Внутрішній кінець зріжте під 45°, зрізом до плати зі світлодіодом.
   Вставте спереду, рівно з панеллю; він тримається тертям. Якщо туго, пройдіть отвір свердлом 3 мм.
3. **Дроти в силову плату:** усі шість (J1, J2, J6, J7, J8, J9) і **шлейф** (≈ 130 мм) у J4;
   ключ не дає вставити його навпаки. Назви надруковані біля клем. **L PSU (J8)** одразу за клемою загніть угору, від плати:
   він **не має лежати на симісторі** Q1 (чорний корпус поруч).
4. **Силова плата**, деталями до вас: заведіть передній і нижній край під два зуби, опустіть і притягніть
   **одним гвинтом M3×6** у куті. Цей гвинт — **під напругою**, коли подано мережу; ззовні його не видно й не дістати.
   Перевірте, що L PSU не притиснуло до симістора.
5. **Перегородка.** Притягніть до неї знизу N PUMP і N PSU двома стяжками 2,5 мм через пари отворів (замки стяжок —
   знизу). Решту дротів і шлейф випустіть у вікна. Заведіть язичок у паз задньої стінки й опустіть передній край.
   Варистор RV1 має ввійти під ковпачок. Ще раз гляньте збоку: L PSU іде над симістором і не торкається його.
   **Без перегородки мережу не вмикати:** вона відділяє 230 В від плати з USB.
6. **Клеми.** Відріжте від планки E.NEXT два шматки по 2 полюси. Покладіть їх у лотки й опустіть лотки на місце:
   вушко лягає на перегородку, гвинти дивляться вперед. Вставте внутрішні дроти й затягніть **через отвори
   спереду**: спершу L (нижчий ряд), потім N. Верхні клеми: L IN, N IN. Нижні клеми: L PUMP, N PUMP. Потягніть кожен дріт.
7. **Запобіжник T5 А 5×20:** у вікні перегородки зніміть кришечку тримача, вставте запобіжник, закрийте. Мережу не під'єднуйте
   до розділу 6.
8. **Плата з USB**, деталями **вниз**, USB вперед: спершу L PSU → J10, N PSU → J11 і шлейф → J5 (плату тримайте поруч
   на ребрі), потім покладіть її на стовпчики. Шлейф лежить уздовж задньої стінки, за білим екраном перегородки, **не біля мережевих дротів**.
9. **Кришка:** заведіть гачок спереду, опустіть, притягніть двома гвинтами **M3×6 з потайною головкою**. **Не M3×8:** вони впруться в дно отвору й
   не притиснуть кришку. Кришка сама притискає плату з USB і клеми. Якщо не сідає,
   не тисніть: десь перетиснутий дріт.

#### Перевірка ізоляції після складання

Обов'язкова до першого ввімкнення: під час складання дріт могло притиснути або пошкодити.

1. Мережа, **насос** і USB-кабель від'єднані.
2. З'єднайте разом чотири клеми корпусу: **L IN, N IN, L PUMP, N PUMP**.
3. **Мегаомметр 500 В**: один щуп — до цих чотирьох клем, другий — до **металевого корпусу роз'єму USB-C** (GND плати).
4. Має бути **> 10 МОм**. Якщо менше — не вмикайте, розберіть корпус і знайдіть причину.
5. Зніміть перемичку з клем.

Повторюйте цю перевірку щоразу, коли відкривали корпус.

### 5. Перша прошивка через USB

1. **Мережа вимкнена, вилка вийнята.** Плата живиться лише від USB-C.
2. Підготуйте ESPHome і `secrets.yaml` ([README](../README_uk.md), розділ 5.1), потім виконайте:
   ```bash
   .venv-esphome/bin/esphome run pump_controller_f_uk.yaml
   ```
   Кнопок натискати не треба, корпус може бути закритий. Якщо порт не з'являється через зіпсовану прошивку: від'єднайте USB, відкрийте
   корпус, тримайте **BOOT**, під'єднайте USB, відпустіть BOOT. Після цього повторіть перевірку ізоляції.
3. У логах: `ac_dimmer` (GPIO10, GPIO3, `Method: leading`, `Interrupt Type: rising`), немає помилки
   `Failed to create GPTimer`, Wi-Fi підключено.
4. Подальші оновлення — по Wi-Fi (OTA).

### 6. Перше ввімкнення з лампою

**Прошивка ще не працювала на справжньому залізі.** Повністю виконайте [first-start.md](./first-start.md), перш ніж під'єднувати насос.
Мережу тут подають **уперше**.

- Перевірка ізоляції пройдена, запобіжник T5 А на місці; інакше не вмикайте.
- Потрібен подовжувач з автоматом 6 А і УЗО 30 мА. Навантаження — лампа розжарювання 60–100 Вт.
- **USB від'єднаний, поки подано мережу.** Логи й оновлення — по Wi-Fi.
- Перевірте рівні 0/25/50/75/100 %, показ струму за токовими кліщами (за потреби змініть `*_reference`)
  і Wi-Fi у закритому корпусі. BL0942 показує напругу й струм лише при поданій мережі.
- Насос — лише після всього цього.

### 7. Встановлення в бокс

Перед під'єднанням дротів вимкніть автомат.

- Бокс стоїть у тіні. Перед контролером — **автомат 6 А** (B6 або C6) і УЗО 30 мА. PE — через шину PE боксу.
- Мережа — **зверху**, насос — **знизу**; L і N підписані на уступах. Дріт до 3,5 мм зовні входить прямо в
  клему; гвинти затягуються спереду із закритим корпусом. Зафіксуйте кожну пару стяжкою через прорізи біля отворів.
- **Ліворуч від корпусу лишіть ≥ 9 мм вільно** (пів модуля): там гаряча стінка. Автомат, що стоїть упритул,
  нагріється до ≈ 76 °C уже при +45 °C.
- **Не закривайте вентиляційні щілини** зверху й знизу.
- USB-C: перед під'єднанням **вимкніть автомат**. Решту часу тримайте в роз'ємі силіконову заглушку. **Не суньте інструмент у
  роз'єм чи в щілини зумера**: тонкий інструмент під кутом може дістати до 230 В на J10/J11, приблизно 50 мм углиб.

### Заміна запобіжника

1. Вимкніть автомат, від'єднайте зовнішні дроти, зніміть корпус з рейки.
2. Відкрутіть два гвинти кришки, підніміть плату з USB разом з дротами й шлейфом і відведіть убік.
3. У вікні перегородки зніміть кришечку тримача, поставте новий запобіжник **T5 А 5×20** і складіть усе назад.
4. Повторіть перевірку ізоляції.

**Після короткого замикання** перевірте симістор, перш ніж знову користуватися пристроєм: він міг вийти з ладу, хоча запобіжник і згорів.
