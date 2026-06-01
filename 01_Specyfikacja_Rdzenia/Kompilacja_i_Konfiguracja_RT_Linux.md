================================================================================
INSTRUKCJA WDROŻENIOWA: KONFIGURACJA ŚRODOWISKA I KOMPILACJA STEROWNIKA
================================================================================
AUTOR PROCEDURY: Dominik Kotowski
STATUS: Metodyczny opis krok po kroku // Zamknięcie warstwy programowej
================================================================================

[1. PRZYGOTOWANIE SYSTEMU OPERACYJNEGO (RT-LINUX)]
Aby zapewnić czas reakcji w skali femtosekundowej, system musi działać na jądrze 
czasu rzeczywistego. Procedura konfiguracji:
1. Pobranie czystego jądra Linux (Kernel.org) oraz oficjalnej łatki patch-RT.
2. Kompilacja jądra z flagą CONFIG_PREEMPT_RT=y (pełne wywłaszczanie wątków).
3. Przypisanie przerwań sprzętowych karty FPGA Xilinx do rdzenia procesora 
   o najwyższym priorytecie (izolacja rdzenia za pomocą komendy isolcpus).

[2. BUDOWANIE PROJEKTU W JĘZYKU RUST]
Sterownik wymaga kompilacji z pełną optymalizacją kodu. Kroki w terminalu:
1. Stworzenie nowego projektu poleceniem: cargo new reactor_core --bin
2. Wklejenie napisanego kodu do pliku src/main.rs.
3. Budowanie pliku binarnego z flagą wydajnościową (Release Mode):
   ➔ Komenda: cargo build --release
   ➔ Wynik: Wygenerowanie zoptymalizowanego pliku wykonywalnego w folderze target/release/.

[3. URUCHOMIENIE I INICJACJA SYSTEMU]
1. Ładowanie sterownika jądra dla komunikacji PCIe z kartą FPGA Xilinx Alveo U50.
2. Uruchomienie programu narzędziowego z uprawnieniami administratora (root):
   ➔ Komenda: sudo ./target/release/reactor_core
3. Odczyt początkowy: Dioda [GREEN] sygnalizuje poprawne wpięcie w sieć PTP i PTA. 
   System melduje stan koherencji i oczekuje na wejście Operatora.

================================================================================
[PROCEDURA ZAKOŃCZONA // KOD SKOMPILOWANY // STOS TECHNOLOGICZNY ZAMKNIĘTY]
================================================================================
