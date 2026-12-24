# First start / Перший запуск

[English](#english) | [Українська](#українська)

## English

This guide is for all variants: H (two boards and modules), M (ready-made modules) and F (printed circuit board, PCB). First finish the assembly and the insulation
test: [`assembly-h.md`](./assembly-h.md), [`assembly-m.md`](./assembly-m.md) or [`assembly-f.md`](./assembly-f.md).

> **Danger: 230 V.** Terminals, dimmer, heatsink and the power part of the PCB are live. Touch nothing while the
> plug is in the socket. Change wiring only with the plug out.
>
> **Never connect USB and mains together.** Flash over USB only with the mains plug out. While mains is on, USB stays
> unplugged; logs and updates go over Wi-Fi.

**This firmware has not yet been proven on real hardware.** Do the steps in order and do not go on if one fails.
Connect the pump only after steps 1–5.
**H:** the case has no USB opening, so do steps 1 and 2 before you close the boards in the case.

You need:

- a supply with a **6 A breaker and a 30 mA RCD**;
- an **incandescent or halogen lamp, 60–100 W** (100 W is better). LED and compact fluorescent lamps are not suitable;
- an AC clamp meter, preferably true RMS;
- a USB-C data cable and a computer with ESPHome and a filled-in `secrets.yaml` (see [README](../README.md)).

### 1. Flash over USB

1. Mains plug out. In your firmware file, set `log_level: DEBUG` so that the log shows the dimmer settings.
2. Connect USB-C and run the command for your variant, then choose the USB port:

   ```sh
   .venv-esphome/bin/esphome run pump_controller_h.yaml   # variant H
   .venv-esphome/bin/esphome run pump_controller_m.yaml   # variant M
   .venv-esphome/bin/esphome run pump_controller_f.yaml   # variant F
   ```

   No USB port? H, M: hold BOOT ("B"), press RESET ("R"), release BOOT. F: unplug USB, open the case, hold BOOT, plug in USB, release BOOT.
3. Check the log. Wi-Fi must connect, and there must be no `Failed to create GPTimer` line.

   | Variant | Pins | Method | Zero-cross edge |
   |---|---|---|---|
   | M | `GPIO10`, `GPIO3` | `Method: leading_pulse` | `Interrupt Type: falling` |
   | H, F | `GPIO10`, `GPIO3` | `Method: leading` | `Interrupt Type: rising` |

   Anything else means the wrong file was flashed: do not go on.
4. **M only, before GPIO3 is connected:** with USB power only, measure Z-C against GND. It must be **≤ 3.3 V**.
   If it is about 5 V, move the dimmer VCC to 3V3. Unplug USB, and only then connect Z-C to GPIO3.

### 2. Check the LED

USB power only, mains plug out. Open `http://<IP>/` (the IP address is in the log).

| State | LED |
|---|---|
| "Pump: Enabled" off | off |
| Working phase | on |
| Rest phase | one short flash every 2 s |
| FAULT ("Fault Detection: Enabled" on, no load, after about 5 s) | double flash every 2 s |

### 3. Lamp instead of the pump

1. Unplug USB. With the mains plug out, connect the **lamp** to the pump output. Tighten all terminals, leave no bare wire, close the case.
   **M: first check the 5 V polarity**, see [`assembly-m.md`](./assembly-m.md), section 7.
2. Turn on mains. Turn "Fault Detection: Enabled" **off** (a lamp may draw less than the 0.3 A fault threshold) and "Pump: Enabled" **off**.
   The lamp must be completely dark.
3. Turn "Pump: Enabled" on and set each level for at least 30 s:
   - 25, 50, 75 %: "Operating Mode" = `P1 Standard`, "P1: Work Time" = 600 s, "Max Power" = "Min Power" = the level;
   - 100 %: "Operating Mode" = `P3 Constant`.
4. Brightness must rise with the level, without flicker or controller restarts. Turn "Pump: Enabled" off: the lamp goes completely dark.

### 4. Compare 25 % and 100 % (required for all variants)

**25 % must be clearly dimmer than 100 %.** If they look the same, the pump would run at almost full power at any setting:
**do not connect the pump**. Turn mains off and see "Lamp at full brightness at any level" below.

Do not change the method for M to `leading`: it gives almost full power at any level.

### 5. Check the current reading

1. Lamp at 100 %. With the mains plug out, put the clamp around **one** insulated lamp wire (L or N, not both). Turn mains on.
2. "Pump Current" must stay steady for a minute (spread below 5 %) and match the clamp meter within **±10 %**.
3. With "Pump: Enabled" off it must fall below **0.1 A**.
4. F: "Mains Voltage" is about 220–240 V, "Mains Frequency" about 50 Hz, "Pump Power" close to the lamp power.

### 6. Connect the pump

1. Mains plug out. Replace the lamp with the pump. A socket on the controller output is handy for step 4.
   PE does not go through the controller: connect it to the PE bar of the box.
2. Turn mains on and **turn "Fault Detection: Enabled" back on**.
3. `P3 Constant`: "Pump Current" is about 1.2–1.5 A. In `P1 Standard` and P2 Economy the pump must start reliably and must not stop or
   hum loudly at the lowest level; if it does, raise "Min Power".
4. In P3, unplug the **pump** from that socket. After 5 s the status must be "FAULT — Awaiting Restart" and the LED must flash twice.
   Plug the pump back in: it restarts by itself after 30 s.

### 7. Check the temperature at full load

- **M (required):** run the pump at 100 % for at least 1 hour with thermocouples on the plastic. The limit is **88 °C** after correction for the
  surroundings. Follow [`assembly-m.md`](./assembly-m.md), section 7, step 5.
- **H:** after 30 minutes in P3, turn mains off and check that no plastic near the heatsink has softened. If it has, do not use the controller.
- **F:** after 30 minutes in P3, measure the case above the triac with an infrared thermometer, **not by hand**. If it is more than about
  **35 °C above the room temperature**, turn the controller off and do not use it until you find the cause.

When everything is fine, set `log_level: INFO` again and update over Wi-Fi: run the command from step 1 and choose the network address.

### Troubleshooting

Turn mains off before touching any wire. After each firmware change, repeat steps 3 and 4 with the lamp. The dimmer settings are in
`firmware/board_esp32c3.yaml` (M) and `firmware/zero_cross_f.yaml` (H, F). For H follow the F advice about the method.

| Problem | What to do |
|---|---|
| Lamp at full brightness at any level | Check the log against the table in step 1. If M already shows `leading_pulse`, try `zero_cross_interrupt_type: RISING`. If that does not help, the zero-cross detector is not working or the triac has failed: check Z-C, replace the module (M) or the triac (F) |
| Lamp does not light | Check Z-C → GPIO3 and GPIO10 → PSM (M) or the soldering (F). Look for `Failed to create GPTimer` in the log. F: try `method: leading_pulse` and leave `RISING` |
| Flicker at all levels | In this order: F: `method: leading_pulse`, leave `RISING`; both: `init_with_half_cycle: false`; M: `zero_cross_interrupt_type: RISING` |
| Flicker only at 25 % or below | Raise `min_power` to `0.1`–`0.2` |
| Current differs from the clamp meter by a constant ratio | H: new `multiply` = 1.0909 × meter / reading, in `firmware/variant_h.yaml`. M: new `multiply` = 9.91 × meter / reading, in `firmware/current_acs712.yaml`. F: adjust `current_reference` or `voltage_reference` in `firmware/current_bl0942.yaml` |
| Weak Wi-Fi (worse than −75 dBm) or reconnects | Try `output_power: 8.5dB` or `12dB` in `firmware/board_esp32c3.yaml`, or move the controller. More power is not always better |
| Restarts or `Guru Meditation` in the log | Do not connect the pump. Try `framework: type: arduino` in `firmware/board_esp32c3.yaml` |
| Nothing helps (M only) | Use the older ESP8266 firmware on a Wemos D1 mini: [`legacy/esp8266/`](../legacy/esp8266/README.md) |

## Українська

Ця інструкція — для всіх варіантів: H (дві плати й модулі), M (готові модулі) і F (друкована плата). Спершу завершіть складання й перевірку
ізоляції: [`assembly-h.md`](./assembly-h.md), [`assembly-m.md`](./assembly-m.md) або [`assembly-f.md`](./assembly-f.md).

> **Небезпечно: 230 В.** Клеми, димер, радіатор і силова частина друкованої плати — під напругою мережі. Не торкайтеся
> нічого, поки вилка в розетці. Проводку змінюйте лише при вийнятій вилці.
>
> **Ніколи не під'єднуйте USB і мережу разом.** Прошивка через USB — лише коли вилку вийнято. Поки подано мережу, USB
> від'єднаний; логи й оновлення — по Wi-Fi.

**Цю прошивку ще не перевірено на справжньому залізі.** Виконуйте кроки по черзі й не йдіть далі, якщо крок не вдався.
Насос під'єднуйте лише після кроків 1–5.
**H:** у корпусі немає отвору під USB, тож кроки 1 і 2 зробіть до того, як закриєте плати в корпусі.

Потрібно:

- живлення через **автомат 6 А і УЗО 30 мА**;
- **лампа розжарювання або галогенна, 60–100 Вт** (краще 100 Вт). Світлодіодні та компактні люмінесцентні не підходять;
- струмові кліщі для змінного струму, бажано true RMS;
- кабель USB-C з передачею даних і комп'ютер з ESPHome та заповненим `secrets.yaml` (див. [README](../README_uk.md)).

### 1. Прошийте через USB

1. Вилку вийнято. У своєму файлі прошивки поставте `log_level: DEBUG`, щоб у логах було видно налаштування димера.
2. Під'єднайте USB-C, виконайте команду для свого варіанта й виберіть USB-порт:

   ```sh
   .venv-esphome/bin/esphome run pump_controller_h_uk.yaml   # варіант H
   .venv-esphome/bin/esphome run pump_controller_m_uk.yaml   # варіант M
   .venv-esphome/bin/esphome run pump_controller_f_uk.yaml   # варіант F
   ```

   Немає USB-порту? H, M: тримайте BOOT («B»), натисніть RESET («R»), відпустіть BOOT. F: від'єднайте USB, відкрийте корпус, тримайте BOOT, під'єднайте USB, відпустіть BOOT.
3. Перегляньте логи. Wi-Fi має під'єднатися, рядка `Failed to create GPTimer` бути не повинно.

   | Варіант | Піни | Метод | Фронт детектора нуля |
   |---|---|---|---|
   | M | `GPIO10`, `GPIO3` | `Method: leading_pulse` | `Interrupt Type: falling` |
   | H, F | `GPIO10`, `GPIO3` | `Method: leading` | `Interrupt Type: rising` |

   Якщо інакше — прошито не той файл: далі не йдіть.
4. **Лише M, до під'єднання GPIO3:** з живленням лише від USB виміряйте Z-C відносно GND. Має бути **≤ 3,3 В**.
   Якщо близько 5 В — перемкніть VCC димера на 3V3. Від'єднайте USB і лише тоді під'єднайте Z-C до GPIO3.

### 2. Перевірте світлодіод

Живлення лише від USB, вилку вийнято. Відкрийте `http://<IP>/` (IP-адреса є в логах).

| Стан | Світлодіод |
|---|---|
| «Pump: Enabled» вимкнено | не світиться |
| Фаза роботи | світиться |
| Фаза паузи | один короткий спалах раз на 2 с |
| FAULT («Fault Detection: Enabled» увімкнено, навантаження немає, приблизно за 5 с) | подвійний спалах раз на 2 с |

### 3. Лампа замість насоса

1. Від'єднайте USB. При вийнятій вилці під'єднайте до виходу насоса **лампу**. Затягніть усі клеми, не лишайте голих жил, закрийте корпус.
   **M: спершу перевірте полярність 5 В** — [`assembly-m.md`](./assembly-m.md), розділ 7.
2. Подайте мережу. **Вимкніть** «Fault Detection: Enabled» (лампа може брати менше за поріг аварії 0,3 А) і **вимкніть** «Pump: Enabled».
   Лампа не має світитися зовсім.
3. Увімкніть «Pump: Enabled» і поставте кожен рівень щонайменше на 30 с:
   - 25, 50, 75 %: «Operating Mode» = `P1 Standard`, «P1: Work Time» = 600 с, «Max Power» = «Min Power» = потрібний рівень;
   - 100 %: «Operating Mode» = `P3 Constant`.
4. Яскравість має зростати з рівнем, без мерехтіння й перезапусків контролера. Вимкніть «Pump: Enabled»: лампа гасне повністю.

### 4. Порівняйте 25 % і 100 % (обов'язково для всіх варіантів)

**На 25 % лампа має світити помітно слабше, ніж на 100 %.** Якщо різниці немає, насос працював би майже на повну за будь-якого налаштування:
**насос не під'єднуйте**. Вимкніть мережу й дивіться «Лампа світить на повну на будь-якому рівні» нижче.

Не змінюйте метод для M на `leading`: він дає майже повну потужність на будь-якому рівні.

### 5. Перевірте показ струму

1. Лампа на 100 %. При вийнятій вилці охопіть кліщами **один** ізольований провід лампи (L або N, не обидва). Подайте мережу.
2. «Pump Current» має бути стабільним протягом хвилини (розкид менше 5 %) і збігатися з кліщами в межах **±10 %**.
3. Коли «Pump: Enabled» вимкнено, показ має впасти нижче **0,1 А**.
4. F: «Mains Voltage» — приблизно 220–240 В, «Mains Frequency» — близько 50 Гц, «Pump Power» — близько до потужності лампи.

### 6. Під'єднайте насос

1. Вилку вийнято. Замініть лампу на насос. Для пункту 4 зручна розетка на виході контролера.
   PE через контролер не йде: під'єднайте його до шини PE боксу.
2. Подайте мережу й **знову ввімкніть «Fault Detection: Enabled»**.
3. `P3 Constant`: «Pump Current» — приблизно 1,2–1,5 А. У `P1 Standard` і P2 Economy насос має впевнено запускатися й не зупинятися та
   не гудіти різко на найнижчому рівні; інакше підніміть «Min Power».
4. У P3 вийміть вилку **насоса** з цієї розетки. За 5 с стан має стати «FAULT — Awaiting Restart», а світлодіод — давати подвійний спалах.
   Поверніть вилку насоса: за 30 с він запуститься сам.

### 7. Перевірте температуру на повному навантаженні

- **M (обов'язково):** насос працює на 100 % щонайменше 1 годину, термопари — на пластику. Межа — **88 °C** з поправкою на
  температуру довкола. Робіть за [`assembly-m.md`](./assembly-m.md), розділ 7, пункт 5.
- **H:** після 30 хвилин у P3 вимкніть мережу й перевірте, що пластик біля радіатора не розм'як. Якщо розм'як, контролером не користуйтеся.
- **F:** після 30 хвилин у P3 виміряйте пірометром, **не рукою**, корпус над симістором. Якщо він гарячіший за повітря в кімнаті більш як на
  **35 °C** (приблизно), вимкніть контролер і не користуйтеся ним, доки не знайдете причину.

Коли все гаразд, поверніть `log_level: INFO` й оновіть прошивку по Wi-Fi: команда з кроку 1, виберіть мережеву адресу.

### Якщо щось не так

Перш ніж торкатися дротів, вимкніть мережу. Після кожної зміни прошивки повторіть кроки 3 і 4 з лампою. Налаштування димера — у
`firmware/board_esp32c3.yaml` (M) і `firmware/zero_cross_f.yaml` (H, F). Для H поради щодо методу ті самі, що для F.

| Проблема | Що робити |
|---|---|
| Лампа світить на повну на будь-якому рівні | Звірте логи з таблицею кроку 1. Якщо на M уже `leading_pulse`, спробуйте `zero_cross_interrupt_type: RISING`. Не допомогло — не працює детектор нуля або пробитий симістор: перевірте Z-C, замініть модуль (M) чи симістор (F) |
| Лампа не світиться | Перевірте Z-C → GPIO3 і GPIO10 → PSM (M) або пайку (F). Пошукайте в логах `Failed to create GPTimer`. F: спробуйте `method: leading_pulse`, `RISING` лишіть |
| Мерехтить на всіх рівнях | По черзі: F — `method: leading_pulse`, `RISING` лишіть; обидва — `init_with_half_cycle: false`; M — `zero_cross_interrupt_type: RISING` |
| Мерехтить лише на 25 % і нижче | Підніміть `min_power` до `0.1`–`0.2` |
| Струм відрізняється від кліщів у сталу кількість разів | H: новий `multiply` = 1,0909 × кліщі / показ, у `firmware/variant_h.yaml`. M: новий `multiply` = 9,91 × кліщі / показ, у `firmware/current_acs712.yaml`. F: підправте `current_reference` або `voltage_reference` у `firmware/current_bl0942.yaml` |
| Слабкий Wi-Fi (гірше за −75 дБм) або перепідключення | Спробуйте `output_power: 8.5dB` чи `12dB` у `firmware/board_esp32c3.yaml` або перемістіть контролер. Більша потужність не завжди краща |
| Перезапуски або `Guru Meditation` у логах | Насос не під'єднуйте. Спробуйте `framework: type: arduino` у `firmware/board_esp32c3.yaml` |
| Нічого не допомогло (лише M) | Старіша прошивка ESP8266 на Wemos D1 mini: [`legacy/esp8266/`](../legacy/esp8266/README.md) |
