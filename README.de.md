**Sprache / Language / Język:** [Polski](README.pl.md) · [English](README.md) · **Deutsch**

# CamTrigger

**Fernsteuerung einer Action-Kamera über Web-Panel und FPV-Fernsteuerung — per Bluetooth.**
Das CamTrigger-Modul verbindet sich per Bluetooth mit der Kamera und steuert
sie, ohne die Kamera zu berühren: Aufnahme starten/stoppen, Modus wechseln,
Ruhezustand und Aufwecken. Ab v1.5.0 zeigt das Modul außerdem den
Kamerastatus im Betaflight-OSD (MSP), und ab v1.6.0 nimmt es nach dem
Scharfschalten der Drohne automatisch auf und steuert die Kamera von der
Fernsteuerung aus. Ab v1.7.14 ändern Sie auch die Kameraeinstellungen
über das Panel.

Ein Produkt der Marke **OZtronic**.

## Unterstützte Boards

Dieselbe Firmware läuft auf zwei Boards — das Panel zeigt das Board neben
der Version (z. B. `FW 1.7.30-C3`), und Updates sind board-bewusst: Ein
Modul sieht und installiert ausschließlich die Datei für **sein eigenes**
Board.

| Board | Status | Update-Datei (Panel / OTA) | Erstes Flashen (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | Haupt-Board, vollständig getestet | `camtrigger-ota-<version>.bin` | Web Flasher oder `firmware/esptool/camtrigger-full-0x0-<version>.bin` |
| **ESP32-WROOM DevKit** (klassischer ESP32) | Port, live getestet am 2026-12-26 | `camtrigger-wroom-ota-<version>.bin` | Web Flasher (WROOM-Taste) oder `firmware/esptool/camtrigger-wroom-full-0x0-<version>.bin` |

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

## Was es kann (v1.7.30)

- Kopplung mit der Kamera über das Web-Panel (Bonding — die Kopplung wird dauerhaft gespeichert),
- findet die Kamera selbst und verbindet sich nach jedem Einschalten
  und nach einem Verbindungsabbruch; weckt auch eine Kamera im Ruhezustand,
- Web-Panel (PL / EN / DE) mit Live-Kamerabildschirm: Modus, REC,
  Akku (auch Ladezustand), Karte — freier Speicher und Anzahl der Dateien,
  verbleibende Aufnahmezeit, Kamerauhr sowie das Aufnahmeformat
  (Auflösung, Bildrate, Objektiv und Stabilisierung), live von der Kamera gelesen,
- Synchronisierung der Kamerauhr bei jeder Verbindung — Dateien von der Kamera
  haben immer das richtige Datum und die richtige Uhrzeit,
- Anzeige der Signalstärke der Verbindung zur Kamera (RSSI) auf dem Kamerabildschirm,
- einstellbare Bluetooth-Leistung in 8 Stufen (von -12 dBm bis MAX +9 dBm)
  — leiser für die Bordelektronik (RC-Empfänger, GPS), stärker
  nur, wenn die Kamera weit entfernt ist; die Einstellung wird im Modul gespeichert,
- Tasten: Start / Stopp, Modi Video / Foto / Multi, Ruhezustand / Aufwecken,
  Selbsttest der Verbindung,
- Kameraeinstellungen über das Panel ändern: Auflösung, Bildrate,
  Objektiv und HyperSmooth-Stabilisierung — das Panel zeigt immer den
  von der Kamera zurückgelesenen Wert, und die Auswahllisten enthalten nur
  Kombinationen, die die Kamera akzeptiert (Kompatibilitätsmatrix),
- Unterstützung des heimischen WLAN-Netzes — das Panel ist auch im Heimnetz erreichbar,
- das WLAN-Panel schaltet sich nur auf Anforderung ein (BOOT-Taste am Modul;
  das Netz des Moduls heißt CamTrigger-XXXX, wobei XXXX das Ende der
  MAC-Adresse des Moduls ist) und nach der eingestellten Leerlaufzeit
  wieder aus — im Alltag arbeitet das Funkmodul ausschließlich für die Kamera;
  Ausnahme: Nach einem Firmware-Update schaltet sich das Panel einmal selbst ein,
- eine RGB-LED, die mit dem Benutzer „spricht": Gelb blinkend = bitte koppeln,
  Gelb = warte auf die Kamera, Blau = verbinde / Befehl angenommen,
  Grün = verbunden, Rot = Aufnahme,
- Kamerastatus im OSD von Betaflight 2025.12+ (MSP, Felder Custom Message 1–4):
  REC und Aufnahmezeit, Formatdaten (z. B. „2.7K60 LIN WYS"), Akku,
  verbleibende Videozeit — Anschluss mit zwei Signalleitungen (TX des
  Moduls an den RX eines freien UART am Flugcontroller, RX des Moduls
  an dessen TX), Konfiguration in der
  Registerkarte Betaflight,
- Aufnahme beim Scharfschalten und Stopp beim Entschärfen mit einstellbarer
  Verzögerung (2–60 s) sowie Steuerung von der Fernsteuerung: Modus-Schalter
  mit 2 oder 3 Positionen (mit Option zum Umkehren der Richtung) und Auslösetaste,
- Firmware-Updates über das Web-Panel (OTA), ohne Kabel — auch
  direkt von GitHub: Das Panel prüft selbst auf neue Versionen und installiert sie.

## So sieht das Panel aus

![Live-Kamerabildschirm — Registerkarte Kamera](screenshots/panel-kamera.png)

| | |
|---|---|
| ![Registerkarte WiFi](screenshots/panel-wifi.png) | ![Firmware-Update](screenshots/panel-aktualizacja.png) |
| ![Informationen zum Modul](screenshots/panel-info.png) | ![FAQ](screenshots/panel-faq.png) |
| ![Registerkarte Abmelden](screenshots/panel-wyloguj.png) | |

## Updates

Für das Update genügt **eine Datei**: `camtrigger-ota-1.7.30.bin`
aus dem Verzeichnis `firmware/` dieses Repositorys (die Zahl im Dateinamen ist
die Firmware-Version). Laden Sie sie herunter und spielen Sie sie im Panel
des Moduls ein (Registerkarte „Aktualisierung") — die Kopplung mit der Kamera
bleibt erhalten. Die Änderungen finden Sie in der Registerkarte **Releases**.

Ab v1.7.23 trägt die Update-Datei den Namen des Boards:
`camtrigger-ota-<version>.bin` für den ESP32-C3 oder
`camtrigger-wroom-ota-<version>.bin` für den ESP32-WROOM — siehe
**Unterstützte Boards** oben, und wählen Sie immer die Datei für
**Ihr** Board.

📄 Schritt-für-Schritt-Anleitung: [instrukcja-ota.pdf](docs/instrukcja-ota.pdf)

Spielen Sie die Datei `camtrigger-webflasher` nicht mit esptool ein — sie ist
ausschließlich für das Update über das Panel bestimmt.

**Erste Installation (empfohlen):** Spielen Sie die Firmware direkt aus dem
Browser mit dem [CamTrigger Web Flasher](https://oztronic.github.io/camtrigger/webflasher/)
ein — Modul per USB anschließen, die Seite in Chrome, Edge oder Opera auf
einem Computer öffnen und auf „Installieren" klicken. Ohne Downloads und
ohne Installation.

Ausnahme für Fortgeschrittene: die erste Installation eines leeren Moduls oder
ein Modul, das nicht reagiert. Das vollständige Image für esptool liegt
separat im Verzeichnis `firmware/esptool/`
(`camtrigger-full-0x0-1.7.30.bin`, Adresse 0x0). Hinweis: Das vollständige Image
löscht den Speicher des Moduls, einschließlich der Kopplung mit der Kamera.
Im Alltag wird diese Datei nicht benötigt.

📄 Schritt-für-Schritt-Anleitung: [instrukcja-esptool.pdf](docs/instrukcja-esptool.pdf)

## Integration mit Betaflight (MSP)

Das Modul kann an den Flugcontroller angeschlossen werden (4 Leitungen: 5 V, GND, TX, RX)
und liefert dann den Kamerastatus im OSD (Custom Message 1–4), Aufnahme beim
Scharfschalten, Stopp beim Entschärfen mit 2–60 s Verzögerung sowie die Steuerung
von der Fernsteuerung (Modus-Schalter mit 2 oder 3 Positionen mit Option zum
Umkehren der Richtung, Auslösetaste). In Betaflight stellen Sie nur den Port (MSP) und die OSD-Felder ein —
die übrige Konfiguration erfolgt im Panel des Moduls, einschließlich des
Auffindens freier AUX-Kanäle in der Registerkarte Receiver.

📄 Schritt-für-Schritt-Anleitung: [instrukcja-msp.pdf](docs/instrukcja-msp.pdf)

## Wenn die Kamera nicht auf Befehle reagiert

> ### ⚠️ KAMERA REAGIERT NICHT AUF BEFEHLE?
> **1.** Klicken Sie im Panel des Moduls auf **„Kopplungen löschen"**.
> **2.** In der Kamera: **Voreinstellungen → Verbindungen → Verbindungen zurücksetzen**.
> **3.** Klicken Sie im Panel auf **„Scannen und verbinden"** und koppeln Sie erneut.
>
> Beide Seiten müssen die Kopplung gleichzeitig vergessen — das ist die
> häufigste Ursache dafür, dass die Kamera trotz bestehender Verbindung
> nicht reagiert.
>
> Hinweis: Nach dem Einspielen des vollständigen Images über USB (Adresse 0x0)
> wird der Speicher des Moduls — einschließlich der Kopplung — gelöscht,
> und die Kopplung muss wiederholt werden. Updates über das Panel (OTA)
> löschen die Kopplung nicht.

## Live-Tests: CamTrigger und ELRS

Das Modul arbeitet auf einer Drohne in dichter Funkumgebung, deshalb haben wir
auf dem Prüfstand getestet, wie die Bluetooth-Verbindung zur Kamera mit einem
arbeitenden ELRS-Sender (2,4 GHz) zurechtkommt:

- Sender in normalem Abstand eingeschaltet — keinerlei Einfluss
  auf die Verbindung zur Kamera,
- Modul ca. 1 m von der Kamera entfernt, Sender auf ca. 40 cm an
  die Kamera herangeführt — Verzögerungen, noch näher Verbindungsabbruch,
- Modul 7–10 cm von der Kamera — selbst ein direkt an die Kamera
  gehaltener Sender macht keinen Unterschied, die Verbindung bleibt stabil.

Fazit: Das Modul gehört nahe an die Kamera — so ist es ausgelegt
(Ziel ca. 3 cm). Das Signal des Moduls ist an der Kamera dann so stark,
dass Störungen durch den Sender keine Rolle spielen. Die Bluetooth-Leistung
lässt sich im Panel zusätzlich senken (Registerkarte Radio), damit das Modul
selbst die übrige Bordelektronik (RC-Empfänger, GPS) möglichst wenig stört.

EN: Live-tested against an ELRS 2.4 GHz transmitter. With the module
mounted 7–10 cm from the camera, the transmitter held right next to
the camera does not disturb the link at all. Mount the module close
to the camera (about 3 cm by design).

## Kompatibilität

- Kameras mit Open-GoPro-Schnittstelle: HERO9 Black, HERO10 Black,
  HERO11 Black, HERO11 Black Mini, HERO12 Black, HERO13 Black.
  **Live bestätigt: GoPro HERO10 Black** — alle Funktionen wurden mit
  dieser Kamera getestet. Die übrigen Modelle arbeiten nach derselben
  Spezifikation, wurden aber noch nicht getestet.
  HERO8 und älter haben keine Open-GoPro-Schnittstelle und arbeiten
  nicht mit dem Modul.
- Hardware des Moduls: ESP32-C3.

## Gut zu wissen

- **Die CHG-Markierung am Akku verschwindet während der Aufnahme** — das ist ein
  Verhalten der Kamera, nicht des Moduls: GoPro pausiert das Laden während
  der Aufnahme (hohe Stromaufnahme und Erwärmung), sodass der Akkustand
  bei einer langen Aufnahme am USB-Kabel langsam sinken kann. Nach dem
  Stopp der Aufnahme setzt das Laden wieder ein, und CHG erscheint erneut.

## Modell und Firmware-Lizenz

Die CamTrigger-Firmware laden Sie **kostenlos** herunter und können sie auf Ihre eigene ESP32-C3-Platine spielen — die Anleitungen stehen in diesem Repository, und weitere Updates lädt das Modul danach selbst über das Panel. Wer eine fertige Lösung bevorzugt, kann ein **OZtronic-Set** kaufen: montierte Platine, Gehäuse, Kabel und Support. Beide Wege sind bei uns willkommen — wir kämpfen nicht gegen Bastler, wir sind selbst daraus hervorgegangen.

Das Projekt entsteht als Hobby, die Firmware ist und bleibt kostenlos. Wenn Sie sich an den nächsten Prototypen beteiligen möchten: Ko-fi (Karte/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK, Polen): buycoffee.to/fpv-taxi

Bedingungen für die Nutzung der Firmware (vollständiger Text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- der Quellcode wird **nicht veröffentlicht** und bleibt Eigentum von OZtronic;
- die Firmware darf heruntergeladen und **für den eigenen Gebrauch** verwendet werden;
- es ist **nicht erlaubt**, die Firmware zu verkaufen (weder allein noch als Bestandteil von Produkten Dritter, einschließlich Platinen mit eingespielter Firmware) oder sie zu verändern.

_In short (EN): the firmware is free to download and use for personal use. The source code is not published. You may not sell the firmware (alone or bundled in third-party products) or modify it. Ready-made kits are sold exclusively by OZtronic._

## Rechtliche Hinweise

CamTrigger ist ein unabhängiges Produkt von OZtronic. Die Kameranamen in der
Rubrik Kompatibilität sind Marken ihrer jeweiligen Inhaber. Dieses Produkt
steht in keiner Verbindung zu ihnen und wird von ihnen nicht unterstützt;
die Namen dienen ausschließlich der Beschreibung der Kompatibilität.

Die Software des Moduls ist proprietär (© OZtronic) und nutzt
Open-Source-Komponenten unter den Lizenzen Apache-2.0 und LGPL-2.1
(u. a. ESP-IDF/Arduino-ESP32, NimBLE) — deren Quellen und Lizenztexte
stehen im Verzeichnis `third-party/` dieses Repositorys.
