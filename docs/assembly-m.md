# Assembly, variant M / Складання варіанта M

[English](#english) | [Українська](#українська)

![Case with the cover removed / Корпус без кришки](../hardware/3d-view/img/m-open.png)

## English

Variant M uses ready-made modules joined by short wires in a printed DIN case (**70 mm, 4 modules**): RobotDyn 8A with
heatsink, ESP32-C3 SuperMini, HLK-PM01 and ACS712-5A. There is no PCB to order, and the modules can be removed: no glue is used.

> **Danger: 230 V.** Work on the wiring only with the breaker off and after checking that there is no voltage. The dimmer
> (including its heatsink), ACS712 IP+/IP−, HLK-PM01, fuse, WAGO and terminals are live. Leave the mains part to a
> qualified electrician. You are responsible for your own build (see the licence section in the [README](../README.md)).

What to buy: [`ordering.md`](./ordering.md). Wires and soldered joints: [`wiring-m.md`](./wiring-m.md).
Flashing and lamp test: [`first-start.md`](./first-start.md). 3D view: [`hardware/3d-view`](../hardware/3d-view/README.md).

### 1. Case parts

| Part | Purpose |
|---|---|
| `base_m.stl`: base | mains on the left, low voltage (LV) on the right; DIN latch at the back |
| `wall_m.stl`: wall | fits from the front **over** the dimmer, ACS712 and HLK-PM01 and separates mains from LV |
| `tray_m.stl`: tray | its solid floor is the second barrier between mains and LV; carries the SuperMini, LED and LV wires |
| `cover_m.stl`: cover | its two screws go **into the tray** |
| `latch_m.stl`: latch | holds the case on the rail |

- **Never power the case without the tray or the wall.** The cover cannot be fastened without the tray.
- Keep at least 6 mm between mains and LV everywhere, through air and along surfaces.

### 2. Check the modules and print

1. Print `gauge_m.stl` and hold the dimmer against it. The board must be 53–58.5 mm long (marks at 53, 57.5 and 58.5), and the
   heatsink edge must not pass the mark on the other side. If it does not fit, **do not print the case**.
2. Other modules: HLK-PM01 34×20.2×15; ACS712 31–31.5×13; SuperMini 22.5×18; enclosed fuse holder up to 25×11.5×12.7 mm.
3. **Print the base, wall, tray and cover in ASA**, not PETG: plastic near the heatsink may reach about 80 °C, and PETG holds only
   70 °C. The wall and tray insulate 230 V from low voltage, so ASA is **mandatory** for them. The latch and gauge may be PETG.
   Do not use PLA for anything. ASA shrinks: check the fit of the modules after printing, before wiring.
   Layer 0.2 mm, 3 perimeters, fan on for bridges. **Turn supports off**; the STL files are already oriented.
   Files: [`hardware/enclosure/output/m/`](../hardware/enclosure/output/m/).
4. Do not block the 2 mm ventilation slots.
5. Fit **3 brass M3 inserts** (Ø4.2 × 4 mm): 1 in the post on the right of the base, 2 in the tray. Soldering iron at 220–250 °C, straight,
   flush with the surface. All screws are **M3×6**.

### 3. Prepare the wires on the bench

Follow the table in [`wiring-m.md`](./wiring-m.md).

1. **Mains.** Cut wires No. 1–9 (the table lengths include an allowance). **First try all mains wires in the base:** put the terminals, holder
   and modules in temporarily, route the wires and trim them. Only then crimp. Use twin ferrules for the pairs
   **No. 2+3, No. 6+7, No. 6 + varistor lead, No. 4 + 100 Ω resistor lead**, and single ferrules for the rest. The length
   cannot be changed after crimping. Use a **ferrule crimper for 0.14–6 mm² (DIN 46228) that supports TWIN ferrules**, and pull on every wire.
2. **Fuse holder:** No. 1 goes to one pin; No. 2, a varistor lead and a capacitor lead go to the other. Solder the second capacitor lead
   to the 100 Ω resistor. Cover everything with heat-shrink.
3. **HLK-PM01:** place it **pins facing you**, with the two close pins (AC, 5 mm apart) **on the left**. Solder No. 3 and 8 to them.
   The pins on the right are 15 mm apart: **upper is +Vo (No. 15), lower is −Vo (No. 16)**. Compare with the markings on the
   module; if they differ, trust the markings. Put heat-shrink on every pin.
4. **Low voltage, no board.** Solder the parts straight into the wires; the diagram is in `wiring-m.md`:
   1. R1 (10 kΩ) goes in series with the ACS712 OUT wire, close to the SuperMini.
   2. To the other end of R1 solder R2 (12 kΩ), C1 (100 nF) and the wire to GPIO1. This is joint S-ADC.
   3. The other ends of R2 and C1, the SuperMini GND wire and a link form S-GND2; the link goes to S-GND1.
   4. Make S-GND1, S-5V and S-3V3 from the table. R3 (1 kΩ) goes from S-3V3 to the long LED leg.
   5. Put **separate heat-shrink on each joint**; leave no bare leads.
   6. Lay the joints **in one layer**, not on top of each other, otherwise the cover may not close.

### 4. Assemble

1. **DIN latch:** insert it from the rail side and slide it down.
2. **Mains parts in the base:** IN terminal (top), PUMP terminal (bottom), WAGO 221-413, capacitor with resistor, varistor, fuse holder.
   Route wire No. 1 between the ribs under the holder. Put cable ties in the slots. **Do not insert the fuse.**
3. **Modules:** dimmer with its heatsink to the left, ACS712 at the top right, HLK-PM01 at the bottom right. Fasten with cable ties.
   Slide a shorter dimmer (53 mm) right to the stop, but keep the heatsink at least 5 mm to the left of where the wall goes.
4. **Mains wires No. 2–9:** connect by the table, tighten the terminals and pull on every wire. Tie No. 4 and 5 to the comb near the
   fuse; tie No. 2, 3 and 7 together in front of the dimmer; tie the rest to the ribs. Keep wires **≥ 5 mm** from the heatsink.
5. **Wall:** lower it from the front over the three modules until it stops. No mains wire may be to the right of it, and no LV wire to the left.
6. **Tray, on the bench:** click the LED into its side seat. Put the SuperMini in its slot, USB-C forward, with a cable tie around the ribs. Lay
   the joints in one layer, **try the cover**, and only then fix the bundle with **two cable ties to the eyes**. Do not drill the tray floor.
7. **Connect the LV wires:** Dupont sockets to the ACS712, dimmer and SuperMini. **Power the dimmer VCC only from 3V3.**
   **Do not connect No. 22 (Z-C) to GPIO3 yet** (see section 6).
8. **Tray into the case:** insert it 1.6 mm to the right, lower it to the stop and slide it **left** so that its tab enters the slot in the left
   wall. Fasten with an M3×6 screw at the top right. Fold the LV wires to the right of the wall.
9. **Do not close the cover yet:** first do section 5, then section 6.

**To change the fuse:** breaker off, check that there is no voltage, remove **only the cover**. The holder is at the top left, above the tray.
**After a short circuit** check the triac before using the device again: it may have failed even though the fuse blew.

**To reach the dimmer terminals** (breaker off, no voltage): cover → tray screw → tray to the right and towards you (the LV wires have about 6 cm of slack) →
unplug Dupont sockets if needed. The HLK-PM01 stays joined to the tray by two soldered wires.

### 5. Continuity and insulation test (no power)

Mains cable disconnected, fuse not inserted:

1. Check every wire against the table. There must be no short between **L and N**.
2. **Insulation tester, 500 V DC:** disconnect the pump and its cable, and unplug USB. Join **IN:L, IN:N, both fuse holder pins, PUMP:L and PUMP:N**
   together (without PUMP, the dimmer output and ACS712 IP+/IP− stay untested). Separately join 5V, 3V3 and GND. Measure
   **mains ↔ LV**: it must be > 10 MΩ. If it is lower, find the fault. If you have no insulation tester, borrow one; do not power the device without this test.

### 6. Before mains: USB only

Mains cable disconnected, fuse not inserted:

1. Flash the firmware: [`first-start.md`](./first-start.md), step 1.
2. Measure Z-C against GND: it must be **≤ 3.3 V**. If it is about 5 V, the dimmer VCC is not on 3V3: correct it. Only then
   connect No. 22 to GPIO3. Check the LED ([`first-start.md`](./first-start.md), step 2).
3. Unplug USB. Fit the **cover** from the front without force; if it springs back, a wire is trapped. Two M3×6 screws go into the tray.

### 7. First power-up, with a lamp

**USB stays unplugged while mains is on.** Logs and updates go over Wi-Fi. Mains is on only with the cover closed.

1. Supply through a **6 A breaker and a 30 mA RCD**.
2. Load: an **incandescent lamp, 60–100 W**, **not the pump**.
3. **Check the 5 V polarity before the electronics get power from the HLK-PM01.** With the breaker off:
   1. Remove the 5V (No. 24) and GND (No. 25) sockets from the SuperMini and 5V (No. 17) from the ACS712. Insulate No. 17.
   2. Put two male jumper wires into sockets No. 24 and 25, lead them out through the USB opening and connect them to a multimeter.
   3. Insert the **T5 A** fuse, close the cover and turn on mains. No. 24 must read **+5 V** (not −5 V).
   4. Breaker off, check that there is no voltage, put the sockets back, close the cover.
4. Turn on mains and do steps 3–5 of [`first-start.md`](./first-start.md): levels and current. Connect the pump only after they **all** pass.
5. **Plastic temperature (required at the first full load).** Breaker off, check that there is no voltage. Stick thermocouples **only on the LV
   side**: on the wall opposite the heatsink and on the tray floor above it. Lead the wires out through the USB opening and close the cover. Run
   the pump at 100 % for at least 1 hour, until the readings stop rising. Add (45 − ambient temperature) to the reading. The result must be
   **≤ 88 °C** (ASA). If it is higher, turn the controller off and do not use it.

### 8. Install in the box

1. Put the box **in the shade** and keep the case slots open. The controller is designed for up to +45 °C around the case.
   **+60 °C is outside the limits** of the HLK-PM01 and the triac: turn the controller off in such heat.
2. PE does not go through the controller; it goes to the PE bar of the box.
3. 35 mm rail, **4 free modules**.
4. **Mains at the top, pump at the bottom.** On both terminals **N is left, L is right** (marked on the case). The terminal screws are reached
   from the front, without taking the case apart.
5. In front of the controller: a **6 A breaker (B6 or C6) and a 30 mA RCD**.

### 9. Optional buzzer

There is no room for a buzzer inside: mount it **outside, in its own box**.

- It must be a **passive** buzzer (the firmware produces the 4 kHz signal itself). GPIO4, active HIGH.
- **Do not connect the buzzer directly to GPIO4**: it draws up to 100 mA. Use a logic-level N-MOSFET (AO3400A or similar): source to GND,
  gate to GPIO4 and through 100 kΩ to GND, drain to the buzzer "−".
- Buzzer "+": a 5 V buzzer to 5V, a 3 V buzzer only to 3V3. Put a Schottky diode across the buzzer, cathode to the same "+".
- A ready-made module must also be passive and switched by a **high** level.
- In `pump_controller_m.yaml` remove `# ` before the line with `firmware/buzzer.yaml`. The tone is `buzzer_frequency`.
- Keep the buzzer wires on the LV side only.

## Українська

Варіант M — готові модулі на коротких дротах у друкованому DIN-корпусі (**70 мм, 4 модулі**):
RobotDyn 8A з радіатором, ESP32-C3 SuperMini, HLK-PM01, ACS712-5A. Замовляти плату не треба,
модулі знімні, без клею.

> **Небезпечно: 230 В.** Усі дії з проводкою — лише коли автомат вимкнено, а відсутність напруги
> перевірено. Димер (разом із радіатором), ACS712 IP+/IP−, HLK-PM01, запобіжник, WAGO і клеми —
> під напругою мережі. Роботи з силовою частиною довіряйте кваліфікованому електрику;
> відповідальність — за вами (див. розділ про ліцензію в [README](../README_uk.md)).

Що купити — [`ordering.md`](./ordering.md). Дроти й паяні місця — [`wiring-m.md`](./wiring-m.md).
Прошивка й перевірка з лампою — [`first-start.md`](./first-start.md). 3D-перегляд — [`hardware/3d-view`](../hardware/3d-view/README.md).

### 1. Деталі корпусу

| Деталь | Що робить |
|---|---|
| `base_m.stl` — основа | ліворуч мережа, праворуч низька напруга (НН); засувка DIN ззаду |
| `wall_m.stl` — стінка | ставиться спереду **поверх** димера, ACS712 і HLK-PM01, відділяє мережу від НН |
| `tray_m.stl` — лоток | його суцільне дно — друга стінка між мережею і НН; на ньому SuperMini, світлодіод і пучок НН |
| `cover_m.stl` — кришка | два її гвинти вкручуються **в лоток** |
| `latch_m.stl` — засувка | тримає корпус на рейці |

- **Не вмикайте корпус без лотка або без стінки.** Без лотка кришку не закріпити.
- Від мережі до НН усюди має бути щонайменше 6 мм — і повітрям, і поверхнями.

### 2. Перевірка модулів і друк

1. Надрукуйте `gauge_m.stl` і прикладіть димер: довжина плати має бути 53–58,5 мм (риски 53, 57,5 і
   58,5), а край радіатора — не далі риски на другому боці. Не сходиться — **не друкуйте корпус**.
2. Решта модулів: HLK-PM01 34×20,2×15; ACS712 31–31,5×13; SuperMini 22,5×18; закритий тримач
   запобіжника до 25×11,5×12,7 мм.
3. **Основу, стінку, лоток і кришку друкуйте з ASA**, не з PETG: біля радіатора димера пластик може
   нагріватися приблизно до 80 °C, а PETG тримає лише 70 °C. Стінка й лоток — це ізоляція між
   230 В і низькою напругою, тому для них ASA **обов'язковий**. Засувку й шаблон можна з PETG. PLA не підходить
   ні для чого. ASA дає усадку: після друку перевірте посадку модулів насухо.
   Шар 0,2 мм, 3 периметри, обдув для містків. **Підтримки вимкніть**, STL уже
   лежать як треба. Файли — у [`hardware/enclosure/output/m/`](../hardware/enclosure/output/m/).
4. Не закривайте вентиляційні щілини 2 мм.
5. **3 латунні вставки M3** (Ø4,2 × 4 мм): колонка в основі праворуч — 1, лоток — 2. Паяльник
   220–250 °C, рівно, до рівня поверхні. Усі гвинти — **M3×6**.

### 3. Дроти на столі

За таблицею [`wiring-m.md`](./wiring-m.md):

1. **Мережа.** Наріжте № 1–9 (у довжинах таблиці вже є запас). **Спершу приміряйте всі мережеві дроти в основі:** тимчасово
   поставте туди клеми, тримач і модулі, прокладіть дроти й підріжте. Лише потім обтискайте: у подвійні наконечники — пари
   **№ 2+3, № 6+7, № 6 + вивід варистора, № 4 + вивід резистора 100 Ом**, решту — в одинарні. Після обтиску довжину
   вже не змінити. Обтискайте **кліщами для втулкових наконечників 0,14–6 мм²
   (DIN 46228) з підтримкою TWIN**; смикніть кожен дріт.
2. **Тримач запобіжника:** № 1 — до однієї ніжки; № 2, вивід варистора й вивід конденсатора — до
   другої. Другий вивід конденсатора спаяйте з резистором 100 Ом. Усе — в термоусадку.
3. **HLK-PM01:** покладіть **ніжками до себе**, двома близькими ніжками (AC, 5 мм між ними) **ліворуч**. № 3 і 8 — на них.
   Праворуч ніжки на відстані 15 мм: **верхня — +Vo (№ 15), нижня — −Vo (№ 16)**. Звірте з написами на
   самому модулі: якщо не збігається, вірте написам. Термоусадка на кожну ніжку.
4. **Низька напруга, без плати.** Деталі впаюються прямо в дроти, схема — у `wiring-m.md`:
   1. R1 (10 кОм) — у розрив дроту ACS712 OUT, біля SuperMini.
   2. До другого виводу R1 — R2 (12 кОм), C1 (100 нФ) і дріт до GPIO1. Це місце S-ADC.
   3. Другі виводи R2 і C1, дріт GND SuperMini і перемичка — S-GND2; перемичка йде до S-GND1.
   4. S-GND1, S-5V, S-3V3 — за таблицею. R3 (1 кОм) — від S-3V3 до довгої ніжки світлодіода.
   5. Кожне місце — **у власну термоусадку**, голих ніжок не лишати.
   6. Паяні місця розкладіть **в один шар**, не одне на одному: інакше кришка може не закритися.

### 4. Складання

1. **Засувку DIN** вставте з боку рейки й посуньте вниз.
2. **Мережева частина в основі.** Клеми IN (вгорі) і PUMP (внизу), WAGO 221-413, конденсатор із резистором,
   варистор, тримач запобіжника. Дріт № 1 — між ребрами під тримачем. Стяжки — у пази. Запобіжник **не вставляйте**.
3. **Модулі.** Димер радіатором ліворуч, ACS712 вгорі праворуч, HLK-PM01 внизу праворуч; притягніть
   стяжками. Коротший димер (53 мм) посуньте вправо до упору, але так, щоб радіатор лишився лівіше
   за місце стінки щонайменше на 5 мм.
4. **Мережеві дроти № 2–9** — за таблицею; затягніть клеми, смикніть кожен дріт. № 4 і 5 — стяжкою до гребінця біля
   запобіжника; № 2, 3 і 7 перед димером — разом однією стяжкою; решту — до ребер. До радіатора — **≥ 5 мм**.
5. **Стінка.** Опустіть спереду поверх трьох модулів до упору. Жоден мережевий дріт не має бути праворуч
   від неї, жоден дріт НН — ліворуч.
6. **Лоток на столі.** Світлодіод заклацніть у гніздо збоку. SuperMini — у паз, USB-C вперед, стяжка навколо ребер. Паяні
   місця розкладіть в один шар, **приміряйте кришку** і лише тоді притягніть пучок **двома стяжками до вушок**. Дно лотка не свердліть.
7. **Під'єднайте НН:** гнізда Dupont на ACS712, димер і SuperMini. **VCC димера — лише від 3V3.** **№ 22 (Z-C) до GPIO3 поки не вставляйте**
   (розділ 6).
8. **Лоток у корпус.** Вставляйте на 1,6 мм правіше, опустіть до упору й посуньте **вліво**: виступ
   зайде в паз лівої стінки. Гвинт M3×6 праворуч угорі. Дроти НН складіть праворуч від стінки.
9. **Кришку поки не закривайте:** спершу розділ 5, потім розділ 6.

**Замінити запобіжник:** вимкніть автомат, перевірте відсутність напруги, зніміть **лише кришку**.
Тримач — ліворуч угорі, над лотком. **Після короткого замикання** перевірте симістор, перш ніж знову користуватися
пристроєм: він міг вийти з ладу, хоча запобіжник і згорів.

**Дістатися клем димера** (автомат вимкнено, напруги немає): кришка → гвинт лотка → лоток вправо й на себе (дроти НН мають запас ≈ 6 см) → за
потреби зніміть гнізда Dupont. HLK-PM01 тримається лотка двома припаяними дротами.

### 5. Прозвонка й мегаомметр (без напруги)

Кабель мережі від'єднано, запобіжник не вставлено:

1. Прозвоніть кожен дріт за таблицею; між **L і N** замикання немає.
2. **Мегаомметр 500 В DC:** насос і його кабель від'єднано. З'єднайте разом **IN:L, IN:N, обидві ніжки тримача, PUMP:L і
   PUMP:N** (без PUMP вихід димера й ACS712 IP+/IP− лишаться неперевіреними), окремо — разом 5V, 3V3 і GND; виміряйте
   **мережа ↔ НН**: > 10 МОм. USB від'єднано. Нижче — шукайте дефект. Немає мегаомметра — не вмикайте, позичте.

### 6. Перед мережею: лише USB

Кабель мережі від'єднано, запобіжник не вставлено:

1. Прошийте контролер: [`first-start.md`](./first-start.md), крок 1.
2. Виміряйте Z-C відносно GND: має бути **≤ 3,3 В**. Якщо ≈ 5 В — VCC димера не від 3V3: виправте. Лише
   тоді вставте № 22 у GPIO3. Перевірте світлодіод ([`first-start.md`](./first-start.md), крок 2).
3. Від'єднайте USB. **Кришка** — спереду, без зусилля; якщо пружинить, десь затиснуто дріт. Два гвинти M3×6 у лоток.

### 7. Перше ввімкнення — через лампу

**USB від'єднаний, поки подано мережу.** Логи й оновлення — по Wi-Fi. Мережу подавайте лише із закритою кришкою.

1. Живлення через **автомат 6 А і УЗО 30 мА**.
2. Навантаження — **лампа розжарювання 60–100 Вт**, **не насос**.
3. **Перевірте полярність 5 В, перш ніж електроніка отримає живлення від HLK-PM01.** Автомат вимкнено:
   1. Вийміть гнізда 5V (№ 24) і GND (№ 25) із SuperMini та 5V (№ 17) із ACS712. № 17 заізолюйте.
   2. У гнізда № 24 і 25 вставте два дроти «тато», виведіть їх через отвір USB і приєднайте до мультиметра.
   3. Вставте запобіжник **T5 А**, закрийте кришку, подайте мережу. На № 24 має бути **+5 В** (не −5 В).
   4. Вимкніть автомат, перевірте відсутність напруги, поверніть гнізда на місце, закрийте кришку.
4. Подайте мережу й виконайте кроки 3–5 з [`first-start.md`](./first-start.md): рівні та струм. Насос — лише коли **всі** вони пройдені.
5. **Температура пластику (обов'язково при першому повному навантаженні).** Вимкніть автомат, перевірте відсутність
   напруги, приклейте термопари **лише з боку НН**: на стінку навпроти радіатора і на дно лотка над ним; дроти виведіть
   через отвір USB. Закрийте кришку, увімкніть насос на 100 % щонайменше на 1 годину, доки покази не перестануть
   рости. До показу додайте (45 − температура довкола). Має бути **≤ 88 °C** (ASA). Більше — вимкніть і не користуйтеся.

### 8. Встановлення в бокс

1. Бокс **у тіні**, щілини корпусу відкриті. Контролер розраховано на температуру довкола корпусу до +45 °C.
   **+60 °C — поза межами** для HLK-PM01 і симістора: за такої спеки контролер треба вимкнути.
2. PE через контролер не йде — він іде шиною боксу.
3. Рейка 35 мм, **4 вільні модулі**.
4. **Мережа — зверху, насос — знизу.** На обох клемах **N ліворуч, L праворуч** (написано на корпусі). Викруткою до
   клем — спереду, без розбирання.
5. Перед контролером — **автомат 6 А (B6 або C6) і УЗО 30 мА**.

### 9. Бузер — необов'язково

Корпус закінчений і без нього, місця для бузера всередині немає: ставте його **зовні, у власній коробочці**.

- Потрібен **пасивний** бузер (активний не підходить: прошивка сама дає меандр 4 кГц). GPIO4, активний рівень HIGH.
- **Не під'єднуйте бузер прямо до GPIO4** — він бере до 100 мА. Потрібен N-MOSFET із логічним рівнем (AO3400A або
  подібний): витік — GND, затвор — GPIO4 і 100 кОм на GND, стік — «−» бузера.
- «+» бузера на 5 В — до 5V, бузера на 3 В — лише до 3V3. Діод Шотткі паралельно бузеру, катодом до того самого «+».
- Готовий модуль — лише пасивний і з керуванням **високим** рівнем.
- У `pump_controller_m_uk.yaml` приберіть `# ` перед рядком із `firmware/buzzer_uk.yaml`; тон — `buzzer_frequency`.
- Дроти бузера — лише з боку НН.
