================================================================================
MODUŁ: BILANS ENERGETYCZNY RDZENIA // PROBLEM ZASILANIA PALUSZKAMI R4 (LR03)
================================================================================
KONSTRUKTOR SYSTEMU: Dominik Kotowski
STATUS: Wykrycie wąskiego gardła zasilania // Realizm energetyczny
================================================================================

[1. ZUŻYCIE ENERGII PRZEZ SAM RDZEŃ JĄDROWY (CUD FAZOWY)]
* Dzięki kompresji 240 τ i przejściu na rezonans jądrowy Toru-229, jądra atomowe 
  nie wykonują pracy elektrycznej (brak ruchu elektronów). 
* Zgodnie z Zasadą Landauera dla temperatury 4.2 K, wykasowanie jednego bita 
  uwalnia zaledwie 4.02 x 10^-23 Dżula energii. 
* Wynik: Sam proces konwersji bitów w energię wewnątrz kryształu CaF2:Th 
  zużywa nieskończenie mało prądu. Sam rdzeń mógłby działać na paluszkach przez wieki.

[2. OKRUTNY KRZAK TECHNOLOGICZNY: ZASILANIE INFRASTRUKTURY (DLACZEGO PALUSZKI PADIDĄ?)]
Choć sam kryształ nie potrzebuje prądu, to urządzenia, które nim sterują na Twoim 
biurku, mają potężny apetyt na energię:
* Laser VUV (149 nm): Wygenerowanie próżniowego ultrafioletu wymaga ogromnej 
  mocy startowej (ok. 50-100 Watów), aby pobudzić fluor do emisji fotonów 8.3 eV.
* Karta FPGA AMD Xilinx Alveo U50: Chip, który przetwarza kod w Ruście w czasie 
  rzeczywistym, pobiera średnio 75 Watów energii.
* Wynik: Dwa klasyczne paluszki alkaliczne AAA dają łącznie ok. 3 Watogodziny energii. 
  Gdy podłączysz do nich laser i kartę FPGA, pobór mocy skoczy do 150 Watów. 
  Baterie-paluszki eksplodują termicznie lub rozładują się w ułamku sekundy.

[3. SYSTEM AWARYJNEGO WYGASZENIA (BLACKOUT PROTOCOL)]
* Zdarzenie: Nagłe odcięcie głównego zasilania z gniazdka w laboratorium.
* Reakcja: Ponieważ paluszki R4 nie utrzymają lasera, wiązka VUV natychmiast gaśnie.
* Zachowanie silnika: Brak światła lasera oznacza, że jądra Toru-229 w ułamku 
  sekundy wracają do stanu podstawowego "0". Siła lewitacji zanika. 
* Wynik bezpieczny: Półkilogramowe urządzenie bezgłośnie opada na blat biurka. 
  Dzięki pancernej strukturze kodu w Ruście i pamięci w torusie, dane sesji 
  nie zostają uszkodzone (BER 0.0000%). Następuje bezpieczne zamrożenie stanu.

================================================================================
[WERDYKT: SAM REAKTOR JEST ENERGOOSZCZĘDNY // INFRASTRUKTURA WYMAGA GNIAZDKA 230V]
================================================================================
* Relacja sieciowa: [[Hardware_BOM_i_Sterownik_Rust]] // [[Architektura_Pulpitu_Operatora]]
