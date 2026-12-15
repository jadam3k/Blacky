# Blacky • BLDC 12 V • PCB po trasowaniu

**55 × 46 mm · 4 warstwy · 85 elementów od góry · 4 otwory M2**

Złącze J2 ma od góry kolejność W, V, U. [Mapa elementów](Blacky-layout.html) pozwala wyszukać oznaczenie i podświetlić pola wybranej sieci. [Opis układu](Blacky.md) zawiera założenia elektryczne.

## Rozkład miedzi

| Warstwa | Funkcja |
|---|---|
| F.Cu | Elementy, mostek trójfazowy, zasilanie, lokalne odsprzęganie, sygnały i boczniki |
| In1.Cu | Płaszczyzna odniesienia GND bez ścieżek sygnałowych |
| In2.Cu | Strefy VM i +3V3 oraz wybrane połączenia sygnałowe |
| B.Cu | Sygnały, w tym pomiary prądu, dodatkowa miedź faz U/V/W i powrót GND przy wejściu |

W projekcie jest 529 odcinków ścieżek, 30 stref i 317 przelotek. Zachowano wszystkie 224 wcześniejsze przelotki. Przesunięto 41 z nich, w tym 14 ze 173 przelotek należących do czterech grup ViaStitcher. Po regeneracji grup należy ponownie sprawdzić odstępy. Położenie niektórych drobnych elementów zmieniono, aby ułatwić wyjście z U1.

## Kontrola projektu

KiCad 10.0.6 po ponownym wypełnieniu stref wykazał 0 naruszeń aktywnych reguł, 0 brakujących połączeń i 0 różnic względem schematu. Niezależne porównanie przypisania 289 pól elektrycznych z listą sieci potwierdziło zgodność.

## Przed produkcją

- Oddzielne odgałęzienia SH_U, SH_V i SH_W prowadzą od boczników. Odniesienie przy R18, R20 i R22 korzysta ze wspólnej masy. Układ nie ma pełnego czteroprzewodowego pomiaru Kelvina. Na prototypie sprawdź przesunięcie zera i zakłócenia pomiaru w czasie przełączania mostka.
- 5 A RMS na fazę to cel projektu. Sprawdź przewężenia miedzi, spadki napięć i nagrzewanie złączy, mostka oraz boczników. DRC nie ocenia obciążalności ani temperatury.
- Potwierdź z producentem stos warstw, impedancję pary CAN i technologię przelotek. Sprawdź drogi powrotne przy podziale VM i +3V3, pastę pól termicznych oraz dostęp do śrub złączy. Impedancja i kompatybilność elektromagnetyczna pozostają niezweryfikowane.
