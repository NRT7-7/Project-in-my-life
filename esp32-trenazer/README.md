# ESP32 trenažér (TPAR)

Интерактивный тренажёр к семестральному тесту по TPAR (MTF STU): ESP32 DevKitC, MicroPython, 8 úloh из семестрального задания.

- `index.html` — тренажёр (всё в одном файле)
- `schemy.html` — схемы всех 8 úloh в стиле учебника Gašpar, Ďuďák (чёрная тема)

Открыть: скачать файл и открыть в браузере, или через GitHub Pages:
`https://nrt7-7.github.io/project-in-my-life/esp32-trenazer/` (работает, когда в репозитории включены Pages).

## Что внутри

- **Сборка схемы** — макетка с ESP32 (38 pin), USB-кабелем к компьютеру и деталями: LED, rezistor (220 Ω, 4k7 …), kondenzátor (104 = 100n), tlačidlo, potenciometer, DHT11, OLED SSD1306, osciloskop. Провода — касанием двух выводов. Шины + / − можно включить или выключить.
- **Проверка схемы** — анализ по электрическим узлам: перевёрнутый LED, нет резистора, сигнал и GND на одной паре ножек кнопки, бегунок потенциометра не на GPIO, перепутаны SDA/SCL, нет подтягивающих резисторов 4k7 (SDA, SCL, DATA DHT11), нет блокирующего конденсатора 100n у модуля, пины 34–39 / 6–11 / TX-RX, 5 V на GPIO, короткое замыкание, нет USB. У частых ошибок есть кнопка «Исправить».
- **Симуляция** — программа из návodu работает на собранной схеме: LED и PWM, кнопки, потенциометр, DHT11, OLED, DAC и осциллограф, Shell Thonny с настоящими ошибками (`OSError: ENODEV`, `ModuleNotFoundError: machine`).
- **Найди ошибку** и **режим экзамена** (случайная úloha, таймер 20 минут, оценка).
- **Код** — заполнить пропуски, найти строку с ошибкой, код под свою схему.
- **Схемы** — схема каждой úlohy в стиле учебника: рамка 1–8 / A–E, флажки GPIO, +3V3, GND, zvyšovacie rezistory 4k7 и blokovacie kondenzátory 100n как в Obr. 12.6. Обозначения (R1, C1, LED1, SEN1…) совпадают с макеткой.
- **Теория** — 49 вопросов с объяснениями. **Шпаргалка** — пины, резисторы, частые ошибки, команды MicroPython.

## Úlohy

1. Jas LED tlačidlami (pod 50 % bliká, pri 25 % svieti)
2. Jas LED potenciometrom (nad 75 % bliká, pri 90 % svieti)
3. Teplota a vlhkosť na displeji, limit 40 %RH
4. Teplota a vlhkosť na displeji, limit 25 °C
5. Generátor priebehov (tlačidlo = typ, potenciometer = amplitúda, DAC GPIO 25)
6. Napätie potenciometra, nad 2 V bliká, nad 2,5 V svieti
7. Napätie na displeji, nad 2,5 V upozornenie
8. Napätie 0,15–3,15 V v 5 pásmach v riadkoch displeja

Zapojenie a kód podľa ESP32 návodu k semestrálke. Návod sám uvádza, že kód nebol odskúšaný na reálnej doske — pred skúškou over na hardvéri.
