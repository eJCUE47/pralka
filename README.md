🧺 Symulator Pralki na Arduino (Tinkercad)

Projekt symuluje podstawowy sterownik pralki oparty na mikrokontrolerze Arduino Uno. System pozwala na wybór jednego z czterech programów prania za pomocą potencjometru, podgląd aktualnego statusu na wyświetlaczu LCD I2C oraz uruchomienie cyklu wirowania silnika za pomocą przycisku.

📋 Funkcjonalności

Wybór trybu pokrętłem (Potencjometr): Płynny podział zakresu odczytu analogowego (0–1023) na 4 tryby pracy.

Sterowanie przyciskiem (START / STOP): Uruchomienie wybranego programu lub awaryjne zatrzymanie trwającego cyklu.

Wyświetlacz LCD 16x2 (I2C): Informowanie użytkownika o wybranym programie, aktualnym statusie pracy oraz zakończeniu prania.

Odliczanie czasu bez blokowania (millis()): Nieblokujące odmierzanie czasu trwania poszczególnych programów.

Sterowanie silnikiem przez przekaźnik: Separacja obwodu sterującego (5V z Arduino) od obwodu zasilania silnika (bateria 9V).

🎛️ Tryby pracy pralki

Nr trybu

Nazwa trybu

Zakres ADC (A0)

Czas trwania cyklu

Zachowanie silnika

1

WOLNY

0 – 255

6000 ms (6 s)

Silnik pracuje (delikatny cykl)

2

SZYBKI

256 – 511

3500 ms (3.5 s)

Silnik pracuje (krótki cykl)

3

BAWELNA

512 – 767

5000 ms (5 s)

Silnik pracuje (standardowy cykl)

4

WYLACZONY

768 – 1023

1500 ms (komunikat)

Silnik zatrzymany (STOP)

🛠️ Użyte komponenty

Arduino Uno R3

Wyświetlacz LCD 16x2 z konwerterem I2C (adres 0x27 lub 0x20)

Potencjometr obrotowy (zalecany 10 kΩ)

Przycisk monostabilny (Tact Switch)

Przekaźnik 5V (np. LU-5-R / moduł przekaźnika)

Silnik DC

Bateria 9V (zasilanie silnika)

Przewody połączeniowe

🔌 Schemat połączeń (Pinout)

1. Wyświetlacz LCD I2C

Pin LCD

Pin Arduino

Opis

GND

GND

Masa zasilania

VCC

5V

Zasilanie 5V

SDA

A4

Linia danych magistrali I2C

SCL

A5

Linia zegara magistrali I2C

2. Elementy sterujące i wykonawcze

Komponent

Pin komponentu

Pin Arduino / Zasilanie

Uwagi

Potencjometr

Lewa nóżka

5V

Zasilanie

Potencjometr

Środkowa nóżka (suwak)

A0

Sygnał analogowy wyboru trybu

Potencjometr

Prawa nóżka

GND

Masa

Przycisk

Lewy górny pin

D7

Konfiguracja INPUT_PULLUP

Przycisk

Prawy dolny pin

GND

Zwarcie do masy po wciśnięciu

Przekaźnik (cewka)

Pin sterujący cewki

D8

Sygnał załączający silnik

Przekaźnik (cewka)

Drugi pin cewki

GND

Masa cewki

Silnik DC + Bateria 9V

Obwód styków roboczych

Bateria 9V (+ przez styki przekaźnika, - bezpośrednio)

Niezależne zasilanie silnika

💻 Wymagane biblioteki

Przed kompilacją upewnij się, że w środowisku Arduino IDE lub Tinkercad zainstalowane są następujące biblioteki:

Wire.h (wbudowana w Arduino IDE)

LiquidCrystal_I2C.h

🚀 Uruchomienie projektu

Złóż układ zgodnie z powyższą tabelą połączeń (lub otwórz projekt w Autodesk Tinkercad).

Wgraj kod źródłowy (pralka.ino) na płytkę Arduino Uno.

Uruchom zasilanie / symulację.

Obracaj potencjometrem, aby wybrać jeden z 4 trybów na ekranie LCD.

Naciśnij przycisk, aby uruchomić wirowanie silnika. Ponowne naciśnięcie przycisku w trakcie pracy przerywa cykl.

⚠️ Uwagi techniczne

Przekaźnik w realnym układzie: W symulatorze Tinkercad cewka przekaźnika LU-5-R jest sterowana bezpośrednio z pinu D8. W fizycznym układzie należy zastosować moduł przekaźnika z optoizolacją lub układ z tranzystorem NPN i diodą prostowniczą (np. 1N4007), aby chronić mikrokontroler przed przepięciami i przeciążeniem prądowym.

Adres ekranu LCD: Jeśli po uruchomieniu podświetlenie ekranu działa, ale nie widać znaków, zmień adres w kodzie z 0x27 na 0x20 (lub wyreguluj kontrast potencjometrem na module I2C).
