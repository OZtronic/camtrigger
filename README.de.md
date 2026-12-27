**Sprache / Language / Język:** [Polski](README.md) · [English](README.en.md) · **Deutsch**

# CamTrigger

**Fernsteuerung einer Action-Kamera über Web-Panel und FPV-Fernsteuerung — per Bluetooth.**
Das CamTrigger-Modul verbindet sich per Bluetooth mit der Kamera und steuert
sie, ohne die Kamera zu berühren: Aufnahme starten/stoppen, Modus wechseln,
Formateinstellungen, Ruhezustand und Aufwecken. Dazu: Kamerastatus im
Betaflight-OSD, Aufnahme beim Scharfschalten, Sendersteuerung und Presets
für Kameraeinstellungen — auch zugeordnet zu Betaflight-Rate-Profilen.

Ein Produkt der Marke **OZtronic**. Aktuelle Firmware-Version: **1.7.37** —
die einzige Version, die in diesem Repository veröffentlicht wird.

📄 **Ausführliche Schritt-für-Schritt-Anleitung:** [instrukcja-krok-po-kroku.pdf](docs/instrukcja-krok-po-kroku.pdf) — vom Flashen über die Kamera-Kopplung und Betaflight bis zum ersten Flug (auf Polnisch).

🌐 **Dieselbe Anleitung als Webseite:** [oztronic.github.io/camtrigger/start](https://oztronic.github.io/camtrigger/start/) — nummerierte Schritt-Karten mit markierten Screenshots und Anschlussplan (auf Polnisch).

## Unterstützte Boards

Dieselbe Firmware läuft auf zwei Boards — das Panel zeigt das Board neben
der Version (z. B. `FW 1.7.37-C3`), und Updates sind board-bewusst: Ein
Modul sieht und installiert ausschließlich die Datei für **sein eigenes**
Board.

| Board | Status | Update-Datei (Panel / OTA) | Erstes Flashen (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | Haupt-Board, vollständig getestet | `camtrigger-ota-<version>.bin` | Web Flasher oder `firmware/esptool/camtrigger-full-0x0-<version>.bin` |
| **ESP32-WROOM DevKit** (klassischer ESP32) | Port, live getestet | `camtrigger-wroom-ota-<version>.bin` | Web Flasher (Board-Auswahl) oder `firmware/esptool/camtrigger-wroom-full-0x0-<version>.bin` |

Die wichtigsten Unterschiede:

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| MSP-Verkabelung | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| BOOT-Taste (Panel) | GPIO9 | GPIO0 |
| Status-LED | RGB-LED auf dem Board — Zustände in Farbe | eingebaute einfarbige LED — dieselben Zustände als Blink- und Pulsrhythmen |
| Bluetooth | BLE 5.0 | BLE 4.2 |
| USB | natives USB | USB-UART-Brückenchip auf dem Board |

⚠️ **Laden Sie immer die Datei für IHR Board herunter.** Ein Build für
das andere Board startet auf Ihrem nicht. Der eingebaute Updater im
Panel schützt Sie (er bietet nur die Datei Ihres Boards an), aber ein
manuelles Hochladen der falschen Datei bedeutet erneutes Flashen über USB.

## Was es kann

- Kopplung mit der Kamera über das Web-Panel (Bonding — die Kopplung wird dauerhaft gespeichert),
- findet die Kamera selbst und verbindet sich nach jedem Einschalten
  und nach einem Verbindungsabbruch; weckt auch eine Kamera im Ruhezustand,
- Web-Panel (PL / EN / DE) mit Live-Kamerabildschirm: Kameramodell und
  -firmware, Modus, REC, Akku (auch Ladezustand), Karte — freier Speicher
  und Anzahl der Dateien, verbleibende Aufnahmezeit, Kamerauhr sowie das
  Aufnahmeformat (Auflösung, Bildrate, Objektiv und Stabilisierung),
  live von der Kamera gelesen,
- Synchronisierung der Kamerauhr bei jeder Verbindung — Dateien von der Kamera
  haben immer das richtige Datum und die richtige Uhrzeit,
- Anzeige der Signalstärke der Verbindung zur Kamera (RSSI) auf dem Kamerabildschirm,
- einstellbare Bluetooth-Leistung in 8 Stufen (von -12 dBm bis MAX +9 dBm)
  — leiser für die Bordelektronik (RC-Empfänger, GPS), stärker
  nur, wenn die Kamera weit entfernt ist; die Einstellung wird im Modul gespeichert,
- Tasten: Start / Stopp, Modi Video / Foto / Multi, Ruhezustand / Aufwecken,
  Selbsttest der Verbindung,
- Kameraeinstellungen über das Panel ändern: Auflösung, Bildrate,
  Objektiv und HyperSmooth-Stabilisierung — das Panel zeigt immer den von
  der Kamera zurückgelesenen Wert, und die Auswahllisten enthalten nur
  Kombinationen, die die Kamera akzeptiert (Kompatibilitätsmatrix),
- **Presets für Kameraeinstellungen:** Preset 1 spiegelt die aktuellen
  Einstellungen des Tabs Kamera — eine Änderung an einer Stelle ändert
  sofort die andere, und auch eine manuelle Formatänderung an der Kamera
  selbst wird in Preset 1 übernommen. Preset 2 ist ein eigener Satz
  Einstellungen; Änderungen speichern sich selbst, und bei verbundener
  Kamera stellt das Modul ihn sofort ein. Presets bleiben auch ohne
  Versorgung erhalten,
- **Presets nach Betaflight-Profil:** Jedem Rate-Profil (1–4) weisen Sie
  ein Preset (oder „keiner") zu, und das Modul stellt die Kamera von
  selbst ein, wenn Sie das Profil am Sender umschalten — nur bei
  verbundener Kamera und nie während einer Aufnahme,
- Unterstützung des Heim-WLANs — das Panel ist auch in Ihrem Heimnetz
  erreichbar; im Feld schaltet das Modul, wenn das gespeicherte Netz
  nicht in der Nähe ist, nach ca. 15 s auf einen eigenen, sauberen AP
  um (das gespeicherte Netz bleibt im Speicher),
- das WLAN-Panel schaltet sich nur auf Wunsch ein (BOOT-Taste am Modul;
  das Modulnetz heißt CamTrigger-XXXX, wobei XXXX das Ende der
  MAC-Adresse des Moduls ist) und nach einer eingestellten Leerlaufzeit
  wieder aus — im Alltag arbeitet der Funk ausschließlich für die Kamera;
  Ausnahme: Nach einem Firmware-Update schaltet sich das Panel einmal
  von selbst ein,
- Tab Funk: WLAN-Leistung des Moduls (nützlich, wenn zwei Module direkt
  nebeneinander arbeiten) und ein eigenes Passwort für das Modulnetz
  (Standard: `camtrigger`),
- eine Status-LED, die mit dem Benutzer „spricht": Gelb blinkend =
  koppeln, Gelb = warte auf Kamera, Blau = verbinden / Befehl angenommen,
  Grün = verbunden, Rot = Aufnahme,
- Kamerastatus im Betaflight-OSD 2025.12+ (MSP, Felder Custom Message 1–4):
  REC und Aufnahmezeit, Formatdaten (z. B. „2.7K60 LIN WYS"), Akku,
  verbleibende Videozeit — Anschluss mit zwei Signalleitungen
  (TX des Moduls an RX eines freien UART am Flugcontroller, RX des
  Moduls an dessen TX), Konfiguration im Tab Betaflight,
- Aufnahme beim Scharfschalten und Stopp beim Entschärfen mit
  einstellbarer Verzögerung (2–60 s), optionaler Ruhezustand der Kamera
  nach dem Stopp sowie Sendersteuerung: Modusschalter mit 2 oder
  3 Positionen (mit Umkehrung der Richtung) und Auslösetaste,
- Firmware-Updates über das Web-Panel (OTA), ganz ohne Kabel — auch
  direkt von GitHub: Das Panel prüft selbst auf neue Versionen und
  installiert sie (siehe Updates).

## Kamerastatus in der Brille

![CamTrigger-Status im Betaflight-OSD — Foto der Brille](screenshots/osd-gogle.jpg)

So sieht der CamTrigger-Status im Betaflight-OSD aus: REC und
Aufnahmezeit, Format, Akku und verbleibende Videozeit — live, ohne
die Brille abzunehmen.

## Updates

Updates erledigt das Modul selbst: Im Panel, Tab „Aktualisierung",
klicken Sie auf **„Nach Updates suchen"** und **„Installieren"** — das
Modul lädt die Datei aus diesem Repository herunter und flasht sie
selbst; die Kamera-Kopplung bleibt erhalten. Das Modul zeigt und
installiert ausschließlich die Datei für sein eigenes Board. Schlägt
ein Download fehl, wiederholt das Modul den Versuch von selbst, und
der Verlauf der Installation steht im Protokoll (Tab Kamera).

Manuelles Update: eine einzige Datei aus dem Ordner `firmware/`
dieses Repositorys (oder aus dem Assets-Bereich des Releases):
`camtrigger-ota-1.7.37.bin` für den ESP32-C3 oder
`camtrigger-wroom-ota-1.7.37.bin` für den ESP32-WROOM. Laden Sie sie
herunter und im Modul-Panel hoch (Tab „Aktualisierung", „Datei wählen").

📄 Schritt-für-Schritt-Anleitung: [instrukcja-ota.pdf](docs/instrukcja-ota.pdf)

**Erste Installation (empfohlen):** Flashen Sie die Firmware direkt aus
dem Browser mit dem [CamTrigger Web Flasher](https://oztronic.github.io/camtrigger/webflasher/) —
Modul per USB anschließen, Seite in Chrome, Edge oder Opera auf einem
Computer öffnen, Ihr Board aus der Liste wählen und „Installieren"
klicken. Ganz ohne Downloads und Installationen.

Nur für Fortgeschrittene: erste Installation eines leeren Moduls oder
ein Modul, das nicht reagiert. Das vollständige esptool-Image liegt
separat im Ordner `firmware/esptool/` (`camtrigger-full-0x0-1.7.37.bin`
für den C3, `camtrigger-wroom-full-0x0-1.7.37.bin` für den WROOM,
Adresse 0x0). Achtung: Ein vollständiges Image löscht den Speicher des
Moduls, einschließlich der Kamera-Kopplung. Im Alltag brauchen Sie
diese Datei nicht.

📄 Schritt-für-Schritt-Anleitung: [instrukcja-esptool.pdf](docs/instrukcja-esptool.pdf)

## Integration mit Betaflight (MSP)

Sie können das Modul an den Flugcontroller anschließen (4 Leitungen:
5 V, GND, TX, RX) und erhalten den Kamerastatus im OSD
(Custom Message 1–4), Aufnahme beim Scharfschalten, Stopp beim
Entschärfen mit 2–60 s Verzögerung, Sendersteuerung (Modusschalter mit
2 oder 3 Positionen mit Umkehrung, Auslösetaste) sowie Kamera-Presets
nach Rate-Profil. In Betaflight stellen Sie nur den Port (MSP) und die
OSD-Felder ein — der Rest wird im Panel des Moduls konfiguriert,
einschließlich des Findens freier AUX-Kanäle im Tab Receiver. Die
Automatik selbst — Aufnahme beim Scharfschalten, Stopp beim
Entschärfen und Kamera-Schlaf — läuft allein über den
Scharfschalt-Zustand aus Betaflight und braucht keinen freien
AUX-Kanal und keine Schalter am Sender; Modusschalter und
Auslösetaste sind ein optionales Extra, sodass die Automatik auch an
einem Sechskanal-Sender ohne freie Schalter vollständig funktioniert.

📄 Schritt-für-Schritt-Anleitung: [instrukcja-msp.pdf](docs/instrukcja-msp.pdf)

## Wenn die Kamera nicht auf Befehle reagiert

> ### ⚠️ KAMERA REAGIERT NICHT AUF BEFEHLE?
> **1.** Klicken Sie im Panel des Moduls auf **„Kopplungen löschen"**.
> **2.** In der Kamera: **Einstellungen → Verbindungen → Verbindungen zurücksetzen**.
> **3.** Klicken Sie im Panel auf **„Scannen & verbinden"** und koppeln Sie erneut.
>
> Beide Seiten müssen die Kopplung gleichzeitig vergessen — das ist die
> häufigste Ursache, wenn die Kamera trotz bestehender Verbindung nicht
> reagiert.
>
> Achtung: Nach dem Flashen eines vollständigen Images über USB
> (Adresse 0x0) ist der Speicher des Moduls — einschließlich der
> Kopplung — gelöscht und die Kopplung muss wiederholt werden. Updates
> über das Panel (OTA) löschen die Kopplung nicht.

## Live-Tests: CamTrigger und ELRS

Das Modul arbeitet an einer Drohne in dichter Funkumgebung, deshalb
haben wir auf dem Tisch geprüft, wie die Bluetooth-Verbindung zur
Kamera mit einer arbeitenden ELRS-Fernsteuerung (2,4 GHz) zurechtkommt:

- Fernsteuerung in normaler Entfernung eingeschaltet — keinerlei
  Einfluss auf die Verbindung zur Kamera,
- Modul ca. 1 m von der Kamera entfernt, Fernsteuerung auf ca. 40 cm
  an die Kamera herangeführt — Verzögerungen, noch näher Verbindungsabbruch,
- Modul 7–10 cm von der Kamera — die Fernsteuerung direkt an der
  Kamera macht keinen Unterschied, die Verbindung hält stabil.

Fazit: Das Modul gehört nahe an die Kamera — so ist es ausgelegt
(Ziel ca. 3 cm). Sein Signal ist an der Kamera dann so stark, dass
Störungen durch die Fernsteuerung keine Rolle spielen. Die
Bluetooth-Leistung können Sie im Panel (Tab Funk) zusätzlich senken,
damit das Modul selbst die übrige Bordelektronik (RC-Empfänger, GPS)
so wenig wie möglich stört.

EN: Live-tested against an ELRS 2.4 GHz transmitter. With the module
mounted 7–10 cm from the camera, the transmitter held right next to
the camera does not disturb the link at all. Mount the module close
to the camera (about 3 cm by design).

## Kompatibilität

- Kameras mit Open-GoPro-Schnittstelle: HERO9 Black, HERO10 Black,
  HERO11 Black, HERO11 Black Mini, HERO12 Black, HERO13 Black.
  **Live bestätigt: GoPro HERO10 Black** — alle Funktionen wurden mit
  dieser Kamera getestet. Die übrigen Modelle folgen derselben
  Spezifikation, wurden aber noch nicht getestet.
  HERO8 und älter haben keine Open-GoPro-Schnittstelle und arbeiten
  nicht mit dem Modul.
- Modul-Hardware: ESP32-C3 Super Mini oder ESP32-WROOM DevKit
  (siehe Unterstützte Boards).

## Gut zu wissen

- **Die CHG-Markierung am Akku verschwindet während der Aufnahme** —
  das ist das Verhalten der Kamera, nicht des Moduls: Die GoPro pausiert
  das Laden während der Aufnahme (hoher Stromverbrauch und Erwärmung),
  sodass der Akkustand bei einer langen Aufnahme an USB-Versorgung
  langsam sinken kann. Nach dem Stopp der Aufnahme lädt sie weiter
  und CHG erscheint wieder.

## Modell und Firmware-Lizenz

Sie können die CamTrigger-Firmware **kostenlos** herunterladen und auf Ihr eigenes ESP32-Board flashen — die Anleitungen stehen in diesem Repository, und weitere Updates holt sich das Modul danach selbst über das Panel. Wer eine fertige Lösung bevorzugt, kann ein **OZtronic-Set** kaufen: montiertes Board, Gehäuse, Kabel und Support. Beide Wege sind bei uns willkommen — wir bekämpfen keine Bastler, wir kommen selbst daher.

Das Projekt entsteht als Hobby, die Firmware ist und bleibt kostenlos. Wenn Sie sich an den nächsten Prototypen beteiligen möchten: Ko-fi (Karte/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Nutzungsbedingungen der Firmware (vollständiger Text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- der Quellcode wird **nicht veröffentlicht** und bleibt Eigentum von OZtronic;
- die Firmware darf heruntergeladen und **für den eigenen Gebrauch** verwendet werden;
- es ist **nicht erlaubt**, die Firmware zu verkaufen (weder allein noch als Bestandteil von Produkten Dritter, einschließlich Boards mit geflashter Firmware) oder sie zu verändern.

_In short (EN): the firmware is free to download and use for personal use. The source code is not published. You may not sell the firmware (alone or bundled in third-party products) or modify it. Ready-made kits are sold exclusively by OZtronic._

## Weitere Produkte von OZtronic

- **[FCbridge](https://github.com/OZtronic/fcbridge)** — ein ESP32-Modul, das die volle Betaflight-Konfiguration über WiFi bringt: Panel und Betaflight-App verbinden sich ohne USB-Kabel mit dem Flugcontroller, auch auf dem Flugfeld.

## Rechtliche Hinweise

CamTrigger ist ein unabhängiges Produkt von OZtronic. Die im Abschnitt
Kompatibilität genannten Kameranamen sind Marken ihrer Eigentümer.
Dieses Produkt steht mit ihnen in keiner Verbindung und wird von ihnen
nicht unterstützt; die Namen dienen ausschließlich der Beschreibung
der Kompatibilität.

Die Software des Moduls ist proprietär (© OZtronic) und nutzt
Open-Source-Komponenten unter den Lizenzen Apache-2.0 und LGPL-2.1
(u. a. ESP-IDF/Arduino-ESP32, NimBLE) — ihre Quellen und Lizenztexte
liegen im Ordner `third-party/` dieses Repositorys.
