# Blacky • BLDC 12 V • schemat 0.2

Kompaktowy sterownik trójfazowy bez czujników Halla. Płytka ma 55 × 46 mm i cztery warstwy. [Opis layoutu](Blacky-layout.md) oraz [mapa pól](Blacky-layout.html) pokazują układ warstw i przypisania sieci. Cel elektryczny 5 A RMS na fazę. Limit poboru z zasilacza należy ustawić osobno po poznaniu jego wydajności. F1 5 A jest propozycją dla wejścia DC.

## Biblioteki
Schemat korzysta z biblioteki Blacky. Wszystkie 30 pozycji ma przypisane footprinty. Nie trzeba ponawiać importu. Zachowaj katalog libs/lcsc dla U1 i Q1–Q6. Pole 9 tranzystora oznacza dren, pole 65 U1 to VSS. Lokalne footprinty L1, J1 i J2 są w Blacky.pretty. R38 montuj tylko na końcu magistrali CAN. Przed produkcją zweryfikuj orientację, wymiary, pastę i zgodność z zamawianą wersją obudowy.

- [L1, Coilcraft, strona 2](https://www.coilcraft.com/getmedia/e52733c0-a71f-4ba0-abab-05a009fe643f/mss6132.pdf)
- [J1 i J2, WJ500V](https://datasheet.lcsc.com/datasheet/pdf/5a3d038c44f6e3872ef57456c5bdf975.pdf?productCode=C8465)
- [Q1–Q6, AON7418](https://www.aosmd.com/sites/default/files/res/datasheets/AON7418.pdf)

## Złącza od pinu 1
|Ref|Sygnały|Funkcja|
|---|---|---|
|J1|+12 V, GND|Zasilacz stabilizowany|
|J2|U, V, W|Silnik|
|J3|CANH, CANL, GND|CAN klasyczny, PA11 RX i PA12 TX przez U2|
|J4|TX, RX, GND|UART 3,3 V z perspektywy MCU, PA9 i PA10|
|J5|PWM, GND, GND|Wejście 3,3 V, PA15 TIM2_CH1|
|J6|VTref, SWDIO, GND|Programator, PA13|
|J7|SWCLK, NRST, GND|Programator, PA14 i PG10|

## Co zmieniło się w wersji 0.2

Główny arkusz A2 zawiera 85 elementów i 57 sieci użytkowych. Pozostawiono 20 niewykorzystanych pinów, w tym NC układu U1 i Vref transceivera U2. Znaczniki PWR_FLAG oznaczają zasilanie zewnętrzne po bezpieczniku i powrót GND. W symbolu U1 piny BOOT1–3 są pasywnymi węzłami kondensatorów ładowanych przez wewnętrzne diody. ERC nie sprawdza ich napięcia. Zewnętrzny zasilacz nie zasila bezpośrednio tych pinów.

|Elementy|Poprzednio|Obecnie|Powód|
|---|---|---|---|
|R24, R26, R28|18 kΩ|47 kΩ, C25819|Zapas zakresu ADC dla obu kierunków prądu|
|C9, C10, C11|1 µF 0603|220 nF 1206, C377088|Mniejszy pobór ładunku z C13 podczas rozruchu|

Pozostałe 79 pozycji zachowało numery LCSC. Używać aktualnego bom.csv. Położenie R38 na schemacie odpowiada węzłowi końcowemu CAN. Dla węzła pośredniego pominąć R38 w montażu.

## Pomiary i sterowanie

|Faza|PWM mostka przez wewnętrzne połączenia U1|Wejście +|Wejście −|Wyjście|
|---|---|---|---|---|
|U|GHS1 / GLS1|PA1|PA3|PA2|
|V|GHS2 / GLS2|PA7|PC5|PA6|
|W|GHS3 / GLS3|PB0|PB2|PB1|

- Zastosować trzy wewnętrzne wzmacniacze OPAMP z zewnętrznym sprzężeniem zwrotnym. W idealnym modelu Vout = 19 × (47 × Vsense+ + 3,3 V) / 48 − 18 × Vsense−. Przy zerowym potencjale dolnego pola bocznika otrzymujemy 1,306 V + 0,0930 V/A × I. Dla ±7,07 A zakres wynosi ok. 0,65–1,96 V. To model nominalny. Rezystory nie tworzą idealnie zrównoważonego wzmacniacza różnicowego. Zmiana wspólnego potencjału o 10 mV daje ok. 6 mV błędu na wyjściu. Po montażu skalibrować każdy kanał i próbkując uwzględnić czasy przewodzenia dolnych tranzystorów.
- Pomiar VM na PA0 ma dzielnik 47 kΩ / 10 kΩ. Przy 12 V na wejściu ADC otrzymuje 2,105 V. Przy około 18,8 V wyczerpuje się zakres idealnego ADC. C18 i rezystancja zastępcza dają ok. 585 Hz. Należy zmierzyć napięcie PA0 przy przepięciach i sprawdzić prąd wstrzykiwany. PC4 mierzy temperaturę przez NTC RT1, nominalnie 1,65 V przy 25°C.
- SCREF ≈ 0,293 V przy typowej rezystancji wewnętrznej 400 kΩ. To awaryjny próg spadku VDS. Do ograniczenia prądu fazowego przewidzieć komparatory i przerwanie sprzętowe PWM. Zweryfikować konfigurację komparatorów, progi DAC i czas reakcji. Na czas resetu, utraty komendy i błędu obserwatora mostek musi pozostawać wyłączony.
- [TARGET] UART 115200 bit/s, CAN klasyczny 500 kbit/s, zegar HSE 16 MHz, PWM mostka 20 kHz. Wejście komendy PWM na J5 jest osobne. Protokół, zakres wypełnienia i czas utraty sygnału wymagają ustalenia. Użyć SWD bez pełnego JTAG, aby zwolnić PA15. J6.1 to pomiar VTref. Nie zasilać płytki z programatora.
- [TARGET] Rozruch bezczujnikowy wymaga parametrów konkretnego silnika, wstępnego ustawienia wirnika i przejścia z otwartej pętli na obserwator po osiągnięciu odpowiedniej prędkości. Brak gwarancji rozruchu z dużym obciążeniem.

## Kontrole przed produkcją

1. [SPEC] ST przewiduje wewnętrzną przetwornicę z domyślnym VCC 8 V i stabilizator 3,3 V do 150 mA łącznie. Sprawdzić budżet MCU, logiki i U2, w tym pobór przy dominującym stanie CAN. Przy 100 mA strata samego LDO wynosi ok. 0,47 W. Zmierzyć temperaturę U1 i zachowanie podczas spadków napięcia zasilacza.
2. [TARGET] Dla C13 = 10 µF i trzech kondensatorów 220 nF uproszczony spadek VCC przy jednoczesnym ładowaniu wynosi 8 × 0,66 / 10,66 ≈ 0,50 V. Dla przykładowego ładunku bramki 65 nC pojedyncza zmiana wyniesie ok. 0,30 V. Zweryfikować efektywną pojemność MLCC, prąd spoczynkowy, doładowanie, czas martwy, dzwonienia oraz BOOT względem OUT oscyloskopem. Nie zakładać ciągłego 100% wypełnienia.
3. [TBD-MEASURE] F1 5 A dotyczy wejścia DC. Przy 5 A RMS w boczniku 5 mΩ strata wynosi 0,125 W. Zweryfikować straty przełączania, grzanie połączeń, rzeczywiste prądy RMS i tętnienia C22/C23. Brak aktywnego układu hamowania i dedykowanej blokady odwrotnej polaryzacji. D2 ogranicza impulsy, nie pochłonie dowolnej energii z silnika. Przed rozruchem sprawdzić dopuszczalne napięcie szyny, reakcję zasilacza na energię zwrotną i skuteczność odcięcia nadprądowego.
4. [TARGET] Umieścić C17 przy VM, C13 blisko VCC i pętli D1, C9–C11 bezpośrednio między BOOT i OUT, C14–C16 w pętlach półmostków. Na obecnej płytce odniesienie pomiarów korzysta ze wspólnej masy. Sprawdzić błąd pomiaru pod obciążeniem i ocenić potrzebę osobnych powrotów Kelvina. Odsunąć analog i HSE od SW oraz węzłów fazowych. Dla 12 pF po obu stronach rezonatora obciążenie 9 pF zakłada ok. 3 pF pojemności pasożytniczej.
5. [TARGET] Zastosować ciągłą płaszczyznę odniesienia. CAN prowadzić jako parę o impedancji różnicowej 120 Ω obliczonej dla wybranego stosu warstw, bez długich odgałęzień. Uwzględnić zbocza niezależnie od częstotliwości. Interfejsy są nieizolowane. Dla długich przewodów rozważyć dodatkową ochronę ESD. Wyprowadzić dostęp pomiarowy do VM, VCC8, 3V3, GND i wyjść OPAMP podczas projektu PCB.
6. [TBD-MEASURE] Sprawdzić obrysy, stronę pinu 1, maskę pasty i przelotki termiczne odsłoniętych pól U1 i Q1–Q6. Zachować wolną przestrzeń na przewody i śruby J1/J2. Po trasowaniu i wypełnieniu stref KiCad wykazał 0 naruszeń aktywnych reguł DRC, 0 brakujących połączeń i 0 różnic względem schematu. Brak prototypu i testów pod obciążeniem.

## Dokumentacja producentów

- [ST DS13630, tabele 6 i 26, sekcje 5 i 7](https://www.st.com/resource/en/datasheet/dm00767609.pdf) — wyprowadzenia, zasilanie, bootstrap, wzmacniacze i przykład aplikacji.
- [ST EVSPIN32G4, schemat płytki ewaluacyjnej](https://www.st.com/content/ccc/resource/technical/layouts_and_diagrams/schematic_pack/group1/93/fd/a5/0b/9f/4a/44/47/EVSPIN32G4_schematics/files/EVSPIN32G4_schematics.pdf/jcr%3Acontent/translations/en.EVSPIN32G4_schematics.pdf) — przykładowe połączenia kontrolera.
- [ST AN5789](https://www.st.com/resource/en/application_note/an5789-considerations-on-bootstrap-circuitry-for-gate-drivers-stmicroelectronics.pdf) — bilans ładunku i ograniczenia bootstrap.
- [TI SN65HVD230](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf) — CAN, RS do GND oraz Vref pozostawione otwarte.
