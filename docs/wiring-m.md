# Wiring, variant M / Проводка варіанта M

[English](#english) | [Українська](#українська)

![Wiring diagram / Схема проводки](../hardware/enclosure/output/m/wiring_m.svg)

## English

> **Danger: 230 V.** Work on the wiring only with the breaker off and after checking that there is no voltage.

In the diagram, red text «230 В: небезпечно» means "230 V: danger", «Низька напруга» means "low voltage",
«Клема IN (мережа)» is the mains input and «Клема PUMP (насос)» is the pump output.

The lengths include a small allowance. **Try each wire in the case before cutting it.**

- Mains: **silicone wire, 0.75 mm², 300/500 V, 180 °C (SiF), outer Ø ≤ 2.4 mm.** PVC is not suitable: the wires
  run next to the dimmer heatsink. Do not bend tighter than 1.5 × Ø (radius ≥ 3.6 mm).
- Low voltage (LV): Dupont wires or 0.14–0.25 mm² silicone, outer Ø ≤ 1.3 mm.

### Wire table

F1 is the fuse holder, PSU the HLK-PM01, MOV the varistor, CAP the capacitor, RES the 100 Ω resistor and C3 the ESP32-C3 SuperMini.
Names starting with S- are soldered joints, described below.

| No. | From | To | Net | Colour | Section, mm² | Length, mm | Ends |
|---|---|---|---|---|---|---|---|
| 1 | IN:L | F1:1 | L | brown | 0.75 | 55 | ferrule 0.75 / solder |
| 2 | F1:2 | DIMMER:IN | L' | brown | 0.75 | 75 | solder / twin ferrule 2×0.75 together with No. 3 |
| 3 | PSU:AC-L | DIMMER:IN | L' | brown | 0.75 | 90 | solder / twin ferrule 2×0.75 together with No. 2 |
| 4 | DIMMER:OUT | ACS712:IP+ | OUT | black | 0.75 | 95 | ferrule 0.75 / twin ferrule 2×0.75 together with the 100 Ω resistor lead |
| 5 | ACS712:IP- | PUMP:L | L_PUMP | black | 0.75 | 115 | ferrule 0.75 on both ends |
| 6 | IN:N | DIMMER:N | N | blue | 0.75 | 60 | twin ferrule 2×0.75 together with the varistor lead / twin ferrule 2×0.75 together with No. 7 |
| 7 | DIMMER:N | WAGO:N | N | blue | 0.75 | 65 | twin ferrule 2×0.75 together with No. 6 / WAGO, strip 11 mm |
| 8 | PSU:AC-N | WAGO:N | N | blue | 0.75 | 45 | solder / WAGO, strip 11 mm |
| 9 | PUMP:N | WAGO:N | N | blue | 0.75 | 70 | ferrule 0.75 / WAGO, strip 11 mm |
| 10 | MOV:1 | F1:2 | L' | — | component lead | — | own lead, soldered to the fuse holder pin |
| 11 | MOV:2 | IN:N | N | — | component lead | — | own lead, twin ferrule 2×0.75 together with No. 6 |
| 12 | CAP:1 | F1:2 | L' | — | component lead | — | own lead, soldered to the fuse holder pin |
| 13 | CAP:2 | RES:1 | SNUB | — | component lead | — | own leads, solder |
| 14 | RES:2 | ACS712:IP+ | OUT | — | component lead | — | own lead, twin ferrule 2×0.75 together with No. 4 |
| 15 | PSU:+5V | S-5V | +5V | any | 0.14–0.25 | 135 | solder / solder |
| 16 | PSU:GND | S-GND1 | GND | any | 0.14–0.25 | 155 | solder / solder |
| 17 | S-5V | ACS712:VCC | +5V | any | 0.14–0.25 | 150 | solder / Dupont socket |
| 18 | ACS712:OUT | R1:1 | ACS_OUT | any | 0.14–0.25 | 150 | Dupont socket / solder |
| 19 | S-GND1 | ACS712:GND | GND | any | 0.14–0.25 | 150 | solder / Dupont socket |
| 20 | S-3V3 | DIMMER:VCC | 3V3 | any | 0.14–0.25 | 125 | solder / Dupont socket |
| 21 | S-GND1 | DIMMER:GND | GND | any | 0.14–0.25 | 125 | solder / Dupont socket |
| 22 | DIMMER:Z-C | C3:GPIO3 | ZC | any | 0.14–0.25 | 170 | Dupont socket on both ends |
| 23 | C3:GPIO10 | DIMMER:PSM | PSM | any | 0.14–0.25 | 170 | Dupont socket on both ends; marked PSM (DIM/PWM) on the board |
| 24 | S-5V | C3:5V | +5V | any | 0.14–0.25 | 55 | solder / Dupont socket |
| 25 | S-GND2 | C3:GND | GND | any | 0.14–0.25 | 55 | solder / Dupont socket |
| 26 | C3:3V3 | S-3V3 | 3V3 | any | 0.14–0.25 | 55 | Dupont socket / solder |
| 27 | S-ADC | C3:GPIO1 | ADC | any | 0.14–0.25 | 55 | solder / Dupont socket |
| 28 | LED:K | C3:GPIO8 | LED_K | any | 0.14–0.25 | 55 | solder / Dupont socket |
| 29 | S-GND1 | S-GND2 | GND | any | 0.14–0.25 | 30 | solder / solder |
| 30 | R1:2 | S-ADC | ADC | — | component lead | — | own lead, solder |
| 31 | R2:1 | S-ADC | ADC | — | component lead | — | own lead, solder |
| 32 | C1:1 | S-ADC | ADC | — | component lead | — | own lead, solder |
| 33 | R2:2 | S-GND2 | GND | — | component lead | — | own lead, solder |
| 34 | C1:2 | S-GND2 | GND | — | component lead | — | own lead, solder |
| 35 | R3:1 | S-3V3 | 3V3 | — | component lead | — | own lead, solder |
| 36 | R3:2 | LED:A | LED_A | — | component lead | — | own leads, solder |

Cover the varistor, capacitor and resistor leads with silicone or heat-shrink tubing along their full length.

### Important

- **Power the RobotDyn dimmer VCC only from the SuperMini 3V3 pin, not from 5 V.** The Z-C output is pulled up to VCC,
  and ESP32-C3 pins cannot withstand 5 V.
- **Twin ferrules (TWIN) 2×0.75 mm²** go into four screw terminals: IN:N, DIMMER:IN, DIMMER:N, ACS712:IP+.
  Terminals of this type (KF301) are rated for 1.5 mm², exactly 2×0.75, with no margin.
  If the terminal on your board is smaller, do not force it: make the joint in a WAGO 221-413.
- Crimp with a **ferrule crimper for 0.14–6 mm² (DIN 46228) that supports TWIN ferrules**; pliers are not suitable.
  Pull on every wire after crimping.
- The 10 kΩ / 12 kΩ divider and the 100 nF capacitor are soldered into the wires next to the SuperMini.
- LED: 1 kΩ resistor to 3V3; GPIO8 is active LOW.

### Soldered joints

**230 V: 5 joints.** For each one: solder, two layers of adhesive-lined heat-shrink rated ≥ 105 °C, and fix the wire with a cable tie.

| Joint | What meets there | Protection |
|---|---|---|
| F1:1 | No. 1 | heat-shrink on the pin, wire between the ribs under the holder |
| F1:2 | No. 2, varistor lead, capacitor lead | heat-shrink, cable tie on the comb |
| CAP–RES | second capacitor lead and the 100 Ω resistor | heat-shrink, cable tie on the cradle |
| PSU:AC-L | No. 3 | heat-shrink on the pin |
| PSU:AC-N | No. 8 | heat-shrink on the pin |

**Low voltage: 10 joints.** No board is needed: the parts are soldered straight into the wires.
Everything else uses Dupont sockets. Buy the SuperMini, dimmer and ACS712 with pin headers already soldered.

```text
ACS712 OUT ──[ R1 10 kΩ ]──●── S-ADC ──────► GPIO1
                           │
                           ├──[ R2 12 kΩ ]──┐
                           │                │
                           └──[ C1 100 nF ]─┴── S-GND2 ──► SuperMini GND
                                                  │
                                                  └── link to S-GND1

3V3 (S-3V3) ──[ R3 1 kΩ ]──► long LED leg, short LED leg ──► GPIO8
```

| Joint | What meets there |
|---|---|
| **S-5V** | No. 15, No. 17, No. 24 |
| **S-GND1** | No. 16, No. 19, No. 21, No. 29 |
| **S-GND2** | No. 25, No. 29, R2 lead, C1 lead |
| **S-3V3** | No. 20, No. 26, R3 lead |
| **S-ADC** | No. 27, R1 lead, R2 lead, C1 lead |
| PSU:+5V | No. 15 and the +Vo pin of the HLK-PM01 (upper of the two right-hand pins, with the pins facing you) |
| PSU:GND | No. 16 and the −Vo pin of the HLK-PM01 (lower of the two right-hand pins) |
| R1:1 | No. 18 and the R1 lead |
| LED:A | long LED leg and the R3 lead |
| LED:K | No. 28 and the short LED leg |

For each joint: twist, solder and cover with its **own** heat-shrink; leave no bare leads. Sleeve the shorter
leads of R1, R2 and C1 too. Tie the finished bundle to the eyes on the tray with two cable ties.

### Optional buzzer

There is no room for a buzzer in the case; it needs its own box. The connection is described at the end of
[`assembly-m.md`](./assembly-m.md).

## Українська

> **Небезпечно: 230 В.** Усі роботи — лише коли автомат вимкнено, а відсутність напруги перевірено.

Довжини вже мають невеликий запас. **Перед різанням прикладіть дріт у корпусі.**

- Мережа — **силікон 0,75 мм², 300/500 В, 180 °C (SiF), зовнішній Ø ≤ 2,4 мм.** ПВХ не
  підходить: дроти йдуть поруч із радіатором димера. Згини — не менше 1,5 × Ø (радіус ≥ 3,6 мм).
- Низька напруга (НН) — дроти Dupont або силікон 0,14–0,25 мм², зовнішній Ø ≤ 1,3 мм.

### Таблиця дротів

F1 — тримач запобіжника, PSU — HLK-PM01, MOV — варистор, CAP — конденсатор, RES — резистор 100 Ом, C3 — ESP32-C3 SuperMini.
Назви на S- — паяні місця, описані нижче.

| № | Звідки | Куди | Коло | Колір | Переріз, мм² | Довжина, мм | Кінці |
|---|---|---|---|---|---|---|---|
| 1 | IN:L | F1:1 | L | коричневий | 0,75 | 55 | гільза 0,75 / пайка |
| 2 | F1:2 | DIMMER:IN | L' | коричневий | 0,75 | 75 | пайка / подвійна гільза 2×0,75 разом з № 3 |
| 3 | PSU:AC-L | DIMMER:IN | L' | коричневий | 0,75 | 90 | пайка / подвійна гільза 2×0,75 разом з № 2 |
| 4 | DIMMER:OUT | ACS712:IP+ | OUT | чорний | 0,75 | 95 | гільза 0,75 / подвійна гільза 2×0,75 разом з виводом резистора 100 Ом |
| 5 | ACS712:IP- | PUMP:L | L_PUMP | чорний | 0,75 | 115 | гільза 0,75 з обох боків |
| 6 | IN:N | DIMMER:N | N | синій | 0,75 | 60 | подвійна гільза 2×0,75 разом з виводом варистора / подвійна гільза 2×0,75 разом з № 7 |
| 7 | DIMMER:N | WAGO:N | N | синій | 0,75 | 65 | подвійна гільза 2×0,75 разом з № 6 / WAGO, зачистити 11 мм |
| 8 | PSU:AC-N | WAGO:N | N | синій | 0,75 | 45 | пайка / WAGO, зачистити 11 мм |
| 9 | PUMP:N | WAGO:N | N | синій | 0,75 | 70 | гільза 0,75 / WAGO, зачистити 11 мм |
| 10 | MOV:1 | F1:2 | L' | — | вивід деталі | — | власний вивід, пайка на ніжці тримача |
| 11 | MOV:2 | IN:N | N | — | вивід деталі | — | власний вивід, подвійна гільза 2×0,75 разом з № 6 |
| 12 | CAP:1 | F1:2 | L' | — | вивід деталі | — | власний вивід, пайка на ніжці тримача |
| 13 | CAP:2 | RES:1 | SNUB | — | вивід деталі | — | власні виводи, пайка |
| 14 | RES:2 | ACS712:IP+ | OUT | — | вивід деталі | — | власний вивід, подвійна гільза 2×0,75 разом з № 4 |
| 15 | PSU:+5V | S-5V | +5V | різні | 0,14–0,25 | 135 | пайка / пайка |
| 16 | PSU:GND | S-GND1 | GND | різні | 0,14–0,25 | 155 | пайка / пайка |
| 17 | S-5V | ACS712:VCC | +5V | різні | 0,14–0,25 | 150 | пайка / гніздо Dupont |
| 18 | ACS712:OUT | R1:1 | ACS_OUT | різні | 0,14–0,25 | 150 | гніздо Dupont / пайка |
| 19 | S-GND1 | ACS712:GND | GND | різні | 0,14–0,25 | 150 | пайка / гніздо Dupont |
| 20 | S-3V3 | DIMMER:VCC | 3V3 | різні | 0,14–0,25 | 125 | пайка / гніздо Dupont |
| 21 | S-GND1 | DIMMER:GND | GND | різні | 0,14–0,25 | 125 | пайка / гніздо Dupont |
| 22 | DIMMER:Z-C | C3:GPIO3 | ZC | різні | 0,14–0,25 | 170 | гніздо Dupont з обох боків |
| 23 | C3:GPIO10 | DIMMER:PSM | PSM | різні | 0,14–0,25 | 170 | гніздо Dupont з обох боків; на платі PSM (DIM/PWM) |
| 24 | S-5V | C3:5V | +5V | різні | 0,14–0,25 | 55 | пайка / гніздо Dupont |
| 25 | S-GND2 | C3:GND | GND | різні | 0,14–0,25 | 55 | пайка / гніздо Dupont |
| 26 | C3:3V3 | S-3V3 | 3V3 | різні | 0,14–0,25 | 55 | гніздо Dupont / пайка |
| 27 | S-ADC | C3:GPIO1 | ADC | різні | 0,14–0,25 | 55 | пайка / гніздо Dupont |
| 28 | LED:K | C3:GPIO8 | LED_K | різні | 0,14–0,25 | 55 | пайка / гніздо Dupont |
| 29 | S-GND1 | S-GND2 | GND | різні | 0,14–0,25 | 30 | пайка / пайка |
| 30 | R1:2 | S-ADC | ADC | — | вивід деталі | — | власний вивід, пайка |
| 31 | R2:1 | S-ADC | ADC | — | вивід деталі | — | власний вивід, пайка |
| 32 | C1:1 | S-ADC | ADC | — | вивід деталі | — | власний вивід, пайка |
| 33 | R2:2 | S-GND2 | GND | — | вивід деталі | — | власний вивід, пайка |
| 34 | C1:2 | S-GND2 | GND | — | вивід деталі | — | власний вивід, пайка |
| 35 | R3:1 | S-3V3 | 3V3 | — | вивід деталі | — | власний вивід, пайка |
| 36 | R3:2 | LED:A | LED_A | — | вивід деталі | — | власні виводи, пайка |

Виводи варистора, конденсатора й резистора — у силіконовій або термоусадковій трубці по всій довжині.

### Важливо

- **VCC димера RobotDyn — лише від 3V3 SuperMini, не від 5 В.** Вихід Z-C підтягнутий до VCC,
  а піни ESP32-C3 не витримують 5 В.
- **Подвійні гільзи (TWIN) 2×0,75 мм²** — у чотирьох гвинтових клемах: IN:N, DIMMER:IN, DIMMER:N,
  ACS712:IP+. Клеми такого типу (KF301) розраховані на 1,5 мм², тобто рівно 2×0,75 — запасу немає.
  Якщо у вашій платі клема менша — не втискайте, а зробіть вузол на WAGO 221-413.
- Обтискати **кліщами для втулкових наконечників 0,14–6 мм² (DIN 46228) з підтримкою TWIN**;
  плоскогубці не підходять. Після обтиску потягніть за кожен дріт.
- Дільник 10 кОм / 12 кОм і конденсатор 100 нФ впаяно в дроти біля SuperMini.
- Світлодіод: резистор 1 кОм до 3V3; GPIO8 активний LOW.

### Паяні з'єднання

**230 В — 5 місць.** Кожне: пайка, термоусадка з клеєм ≥ 105 °C у 2 шари, дріт закріплено стяжкою.

| Місце | Що сходиться | Захист |
|---|---|---|
| F1:1 | № 1 | термоусадка на ніжці, дріт між ребрами під тримачем |
| F1:2 | № 2, вивід варистора, вивід конденсатора | термоусадка, стяжка на гребінці |
| CAP–RES | другий вивід конденсатора і резистор 100 Ом | термоусадка, стяжка на ложі |
| PSU:AC-L | № 3 | термоусадка на ніжці |
| PSU:AC-N | № 8 | термоусадка на ніжці |

**Низька напруга — 10 місць**, плата не потрібна: деталі впаяно прямо в дроти.
Решта — гнізда Dupont. SuperMini, димер і ACS712 беріть із запаяними штирями.

```text
ACS712 OUT ──[ R1 10 кОм ]──●── S-ADC ──────► GPIO1
                            │
                            ├──[ R2 12 кОм ]──┐
                            │                 │
                            └──[ C1 100 нФ ]──┴── S-GND2 ──► GND SuperMini
                                                    │
                                                    └── перемичка до S-GND1

3V3 (S-3V3) ──[ R3 1 кОм ]──► довга ніжка LED, коротка ніжка LED ──► GPIO8
```

| Місце | Що сходиться |
|---|---|
| **S-5V** | № 15, № 17, № 24 |
| **S-GND1** | № 16, № 19, № 21, № 29 |
| **S-GND2** | № 25, № 29, вивід R2, вивід C1 |
| **S-3V3** | № 20, № 26, вивід R3 |
| **S-ADC** | № 27, вивід R1, вивід R2, вивід C1 |
| PSU:+5V | № 15 і ніжка +Vo HLK-PM01 (верхня з двох правих, коли ніжки дивляться на вас) |
| PSU:GND | № 16 і ніжка −Vo HLK-PM01 (нижня з двох правих) |
| R1:1 | № 18 і вивід R1 |
| LED:A | довга ніжка LED і вивід R3 |
| LED:K | № 28 і коротка ніжка LED |

Кожне місце: скрутити, спаяти, закрити **власною** термоусадкою; голих ніжок не лишати. Коротші
виводи R1, R2 і C1 — теж у трубку. Готовий пучок двома стяжками притягніть до вушок лотка.

### Бузер — необов'язково

У корпусі місця під бузер немає, потрібна окрема коробочка. З'єднання описано в кінці
[`assembly-m.md`](./assembly-m.md).
