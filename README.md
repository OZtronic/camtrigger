**Język / Language / Sprache:** **Polski** · [English](README.en.md) · [Deutsch](README.de.md)

# CamTrigger

**Zdalne sterowanie kamerą sportową z panelu i aparatury FPV — przez Bluetooth.**
Moduł CamTrigger łączy się z kamerą przez Bluetooth i pozwala sterować nią
bez dotykania kamery: start/stop nagrywania, zmiana trybu, ustawienia formatu,
uśpienie i wybudzenie. Do tego status kamery w OSD Betaflight, nagrywanie po
uzbrojeniu drona, sterowanie z aparatury i presety ustawień kamery — także
przypisane do profili Betaflight.

Produkt marki **OZtronic**. Bieżąca wersja firmware: **1.7.37** — to jedyna
wersja udostępniana w tym repozytorium.

📄 **Pełna instrukcja krok po kroku:** [instrukcja-krok-po-kroku.pdf](docs/instrukcja-krok-po-kroku.pdf) — od wgrania firmware, przez parowanie kamery i Betaflight, do pierwszego lotu.

🌐 **Ta sama instrukcja jako strona WWW:** [oztronic.github.io/camtrigger/start](https://oztronic.github.io/camtrigger/start/) — numerowane karty kroków z podświetlonymi screenami i schematem podłączenia.

## Wspierane płytki

Ten sam firmware działa na dwóch płytkach — panel pokazuje płytkę obok
wersji (np. `FW 1.7.37-C3`), a aktualizacje są świadome płytki: moduł
widzi i instaluje wyłącznie plik dla **własnej** płytki.

| Płytka | Status | Plik do aktualizacji (panel / OTA) | Pierwsze wgranie (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | płytka główna, w pełni przetestowana | `camtrigger-ota-<wersja>.bin` | web flasher albo `firmware/esptool/camtrigger-full-0x0-<wersja>.bin` |
| **ESP32-WROOM DevKit** (klasyczne ESP32) | port, przetestowany na żywo | `camtrigger-wroom-ota-<wersja>.bin` | web flasher (wybór płytki na liście) albo `firmware/esptool/camtrigger-wroom-full-0x0-<wersja>.bin` |

Najważniejsze różnice:

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| Okablowanie MSP | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| Przycisk BOOT (panel) | GPIO9 | GPIO0 |
| Dioda statusu | dioda RGB na płytce — stany pokazywane kolorami | wbudowana jednokolorowa LED — te same stany jako rytmy mrugania i pulsowania |
| Bluetooth | BLE 5.0 | BLE 4.2 |
| USB | natywne USB | mostek USB-UART na płytce |

⚠️ **Zawsze pobieraj plik dla SWOJEJ płytki.** Build dla drugiej płytki
na Twojej nie wstanie. Wbudowana aktualizacja z panelu Cię chroni
(pokazuje tylko plik Twojej płytki), ale ręczne wgranie złego pliku
oznacza ponowne wgrywanie przez USB.

## Co potrafi

- parowanie z kamerą z panelu web (bonding — parowanie zapisuje się na stałe),
- sam znajduje kamerę i łączy się z nią po włączeniu i po zerwaniu
  połączenia; wybudza też uśpioną kamerę,
- panel web (PL / EN / DE) z ekranikiem kamery na żywo: model i firmware
  kamery, tryb, REC, bateria (też ładowanie), karta — wolne miejsce
  i liczba plików, pozostały czas nagrania, zegar kamery oraz format
  nagrywania (rozdzielczość, liczba klatek, obiektyw i stabilizacja)
  czytany na żywo z kamery,
- synchronizacja zegara kamery przy każdym połączeniu — pliki z kamery
  mają zawsze poprawną datę i godzinę,
- wskaźnik siły sygnału połączenia z kamerą (RSSI) na ekraniku kamery,
- regulowana moc Bluetooth w 8 stopniach (od -12 dBm do MAX +9 dBm)
  — ciszej dla elektroniki pokładowej (odbiornik RC, GPS), mocniej
  tylko gdy kamera jest daleko; ustawienie zapisuje się w module,
- przyciski: Start / Stop, tryby Wideo / Zdjęcie / Multi, Uśpij / Wybudź,
  autotest połączenia,
- zmiana ustawień kamery z panelu: rozdzielczość, liczba klatek,
  obiektyw i stabilizacja HyperSmooth — panel zawsze pokazuje wartość
  odczytaną z kamery z powrotem, a listy wyboru zawierają tylko
  kombinacje, które kamera przyjmuje (macierz zgodności),
- **presety ustawień kamery:** Preset 1 to lustro bieżących ustawień
  z zakładki Kamera — zmiana w jednym miejscu od razu zmienia drugie,
  a ręczna zmiana formatu na samej kamerze też zapisuje się do Presetu 1.
  Preset 2 to osobny zestaw ustawień; zmiany zapisują się same, a przy
  połączonej kamerze moduł stosuje go od razu. Presety przeżyją wyłączenie
  zasilania,
- **automat presetów wg profili Betaflight:** każdemu profilowi rate
  (1–4) przypisujesz preset albo „brak", a moduł sam ustawia kamerę,
  gdy przełączysz profil na aparaturze — działa tylko przy połączonej
  kamerze i nigdy w trakcie nagrywania,
- obsługa domowej sieci WiFi — panel dostępny też w sieci domowej;
  w terenie, gdy zapisanej sieci nie ma w pobliżu, moduł po ok. 15 s
  przechodzi na czyste własne AP (zapisana sieć zostaje w pamięci),
- panel WiFi włącza się tylko na żądanie (przycisk BOOT na module;
  sieć modułu nazywa się CamTrigger-XXXX, gdzie XXXX to końcówka
  adresu MAC modułu) i gaśnie po ustawionym czasie bezczynności —
  na co dzień radio pracuje wyłącznie dla kamery; wyjątek: po
  aktualizacji firmware panel włącza się sam jeden raz,
- zakładka Radio: moc WiFi modułu (przydatna, gdy dwa moduły pracują
  obok siebie) i własne hasło sieci modułu (domyślnie `camtrigger`),
- dioda statusu, która „gada" z użytkownikiem: żółta migająca = sparuj
  mnie, żółta = czekam na kamerę, niebieska = łączę / przyjąłem
  komendę, zielona = połączono, czerwona = nagrywanie,
- status kamery w OSD Betaflight 2025.12+ (MSP, pola Custom Message 1–4):
  REC i czas nagrania, dane formatu (np. „2.7K60 LIN WYS”), bateria,
  pozostały czas filmu — podłączenie dwoma przewodami sygnałowymi
  (TX modułu do RX wolnego UART-u w kontrolerze lotu, a RX modułu
  do jego TX), konfiguracja w zakładce Betaflight,
- nagrywanie po uzbrojeniu i stop po rozbrojeniu z regulowanym
  opóźnieniem (2–60 s), opcjonalne uśpienie kamery po stopie oraz
  sterowanie z aparatury: przełącznik trybów 2- lub 3-pozycyjny
  (z opcją odwrócenia kierunku) i przycisk migawki,
- aktualizacje firmware przez panel web (OTA), bez kabla — także
  wprost z GitHuba: panel sam sprawdza nowe wersje i je instaluje
  (patrz sekcja Aktualizacje).

## Status kamery w goglach

![Status kamery w OSD Betaflight — zdjęcie gogli](screenshots/osd-gogle.jpg)

Tak wygląda status CamTriggera w OSD Betaflight: REC i czas nagrania,
format, bateria i pozostały czas filmu — na żywo, bez zdejmowania gogli.

## Aktualizacje

Aktualizacje załatwia sam moduł: w panelu, w karcie „Aktualizacja”,
klikasz **„Sprawdź aktualizacje”** i **„Instaluj”** — moduł pobiera
plik z tego repozytorium i wgrywa go sam, a parowanie z kamerą zostaje
zachowane. Moduł pokazuje i instaluje wyłącznie plik dla własnej
płytki. Gdyby pobieranie się nie powiodło, moduł ponawia próbę sam,
a przebieg instalacji zapisuje w dzienniku (zakładka Kamera).

Aktualizacja ręczna: do wgrania służy **jeden plik** z katalogu
`firmware/` tego repozytorium (albo z sekcji Assets wydania):
`camtrigger-ota-1.7.37.bin` dla ESP32-C3 albo
`camtrigger-wroom-ota-1.7.37.bin` dla ESP32-WROOM. Pobierz go i wgraj
w panelu modułu (karta „Aktualizacja”, „Wybierz plik”).

📄 Instrukcja krok po kroku: [instrukcja-ota.pdf](docs/instrukcja-ota.pdf)

**Pierwsza instalacja (zalecana):** wgraj firmware prosto z przeglądarki
przez [CamTrigger Web Flasher](https://oztronic.github.io/camtrigger/webflasher/) —
podłącz moduł przez USB, otwórz stronę w Chrome, Edge albo Operze
na komputerze, wybierz swoją płytkę z listy i kliknij „Zainstaluj".
Bez pobierania i instalowania czegokolwiek.

Wyjątek dla zaawansowanych: pierwsza instalacja pustego modułu albo
moduł, który nie odpowiada. Pełny obraz dla esptool leży osobno,
w katalogu `firmware/esptool/` (`camtrigger-full-0x0-1.7.37.bin` dla C3,
`camtrigger-wroom-full-0x0-1.7.37.bin` dla WROOM, adres 0x0). Uwaga:
pełny obraz kasuje pamięć modułu, w tym parowanie z kamerą. Na co dzień
ten plik nie jest potrzebny.

📄 Instrukcja krok po kroku: [instrukcja-esptool.pdf](docs/instrukcja-esptool.pdf)

## Integracja z Betaflight (MSP)

Moduł można podpiąć do kontrolera lotu (4 przewody: 5 V, GND, TX, RX)
i dostać status kamery w OSD (Custom Message 1–4), nagrywanie po
uzbrojeniu, stop po rozbrojeniu z opóźnieniem 2–60 s, sterowanie
z aparatury (przełącznik trybów 2- lub 3-pozycyjny z opcją odwrócenia
kierunku, przycisk migawki) oraz automat presetów kamery wg profili
rate. Po stronie Betaflight ustawiasz tylko port (MSP) i pola OSD —
reszta konfiguracji jest w panelu modułu, łącznie ze znalezieniem
wolnych kanałów AUX w zakładce Receiver. Sam automat — nagrywanie po
uzbrojeniu, stop po rozbrojeniu i uśpienie kamery — działa na samym
stanie uzbrojenia z Betaflight i nie wymaga żadnego wolnego kanału
AUX ani przełączników na aparaturze; przełącznik trybów i migawka to
opcjonalny dodatek, więc np. na aparaturze sześciokanałowej bez
wolnych przełączników automat działa w pełni.

📄 Instrukcja krok po kroku: [instrukcja-msp.pdf](docs/instrukcja-msp.pdf)

## Gdy kamera nie reaguje na komendy

> ### ⚠️ KAMERA NIE REAGUJE NA KOMENDY?
> **1.** W panelu modułu kliknij **„Wyczyść parowania"**.
> **2.** W kamerze: **Preferencje → Połączenia → Resetuj połączenia**.
> **3.** W panelu kliknij **„Skanuj i połącz"** i sparuj od nowa.
>
> Obie strony muszą zapomnieć parowanie jednocześnie — to najczęstsza
> przyczyna braku reakcji kamery mimo nawiązanego połączenia.
>
> Uwaga: po wgraniu pełnego obrazu przez USB (adres 0x0) pamięć
> modułu — w tym parowanie — jest kasowana i sparowanie trzeba
> powtórzyć. Aktualizacje przez panel (OTA) parowania nie kasują.

## Testy na żywo: CamTrigger a ELRS

Moduł pracuje na dronie w gęstym otoczeniu radiowym, dlatego na stole
sprawdziliśmy, jak łącze Bluetooth z kamerą znosi pracującą aparaturę
ELRS 2,4 GHz:

- aparatura włączona w normalnej odległości — brak jakiegokolwiek
  wpływu na łącze z kamerą,
- moduł ok. 1 m od kamery, aparatura przysunięta na ok. 40 cm do
  kamery — lagi, a jeszcze bliżej zerwanie połączenia,
- moduł 7–10 cm od kamery — aparatura przysunięta nawet do samej
  kamery nie robi różnicy, łącze trzyma stabilnie.

Wniosek: moduł należy montować blisko kamery — tak jest zaprojektowany
(docelowo ok. 3 cm). Sygnał modułu jest wtedy przy kamerze na tyle
mocny, że zakłócenia od aparatury nie mają znaczenia. Moc Bluetooth
można dodatkowo obniżyć w panelu (zakładka Radio), żeby moduł sam jak
najmniej zakłócał resztę elektroniki pokładowej (odbiornik RC, GPS).

EN: Live-tested against an ELRS 2.4 GHz transmitter. With the module
mounted 7–10 cm from the camera, the transmitter held right next to
the camera does not disturb the link at all. Mount the module close
to the camera (about 3 cm by design).

## Zgodność

- Kamery z interfejsem Open GoPro: HERO9 Black, HERO10 Black,
  HERO11 Black, HERO11 Black Mini, HERO12 Black, HERO13 Black.
  **Potwierdzone na żywo: GoPro HERO10 Black** — wszystkie funkcje
  przetestowane z tą kamerą. Pozostałe modele działają według tej
  samej specyfikacji, ale nie były jeszcze testowane.
  HERO8 i starsze nie mają interfejsu Open GoPro i nie współpracują
  z modułem.
- Sprzęt modułu: ESP32-C3 Super Mini albo ESP32-WROOM DevKit
  (patrz sekcja Wspierane płytki).

## Warto wiedzieć

- **Znacznik CHG przy baterii znika podczas nagrywania** — to zachowanie
  kamery, nie modułu: GoPro wstrzymuje ładowanie na czas nagrywania
  (duży pobór prądu i nagrzewanie), więc przy długim nagraniu na kablu
  USB procent baterii może powoli spadać. Po zatrzymaniu nagrania
  ładowanie wraca i CHG pojawia się ponownie.

## Model i licencja firmware

Firmware CamTriggera pobierzesz **za darmo** i możesz wgrać go na własną płytkę ESP32 — instrukcje są w tym repozytorium, a kolejne aktualizacje moduł pobiera potem sam z panelu. Kto woli gotowe rozwiązanie, może kupić **zestaw OZtronic**: zmontowana płytka, obudowa, kabelek i wsparcie. Obie drogi są u nas mile widziane — nie walczymy z majsterkowiczami, sami z tego wyrośliśmy.

Projekt powstaje hobbystycznie, firmware jest i będzie darmowy. Jeśli chcesz dorzucić się do kolejnych prototypów: Ko-fi (karta/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Warunki korzystania z firmware (pełny tekst: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- kod źródłowy **nie jest publikowany** i pozostaje własnością OZtronic;
- firmware wolno pobierać i używać **na własny użytek**;
- **nie wolno** sprzedawać firmware (samego ani jako składnika produktów osób trzecich, w tym płytek z wgranym firmware) ani go modyfikować.

_In short (EN): the firmware is free to download and use for personal use. The source code is not published. You may not sell the firmware (alone or bundled in third-party products) or modify it. Ready-made kits are sold exclusively by OZtronic._

## Pozostałe produkty OZtronic

- **[FCbridge](https://github.com/OZtronic/fcbridge)** — moduł ESP32, który przenosi pełną konfigurację Betaflight na WiFi: panel i aplikacja Betaflight łączą się z kontrolerem bez kabla USB, także w terenie.

## Informacje prawne

CamTrigger to niezależny produkt OZtronic. Nazwy kamer wymienione
w sekcji Zgodność są znakami towarowymi ich właścicieli. Ten produkt
nie jest z nimi powiązany ani przez nich wspierany; nazwy służą
wyłącznie opisowi zgodności.

Oprogramowanie modułu jest własnościowe (© OZtronic) i korzysta
z komponentów open source na licencjach Apache-2.0 i LGPL-2.1
(m.in. ESP-IDF/Arduino-ESP32, NimBLE) — ich źródła i teksty licencji
są dostępne w katalogu `third-party/` tego repozytorium.
