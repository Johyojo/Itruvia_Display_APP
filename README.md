# E-Bike Display v0.4 – BLE-Cockpit und Einstellungen

Separate Kopie der vom Nutzer erfolgreich getesteten v0.3. **v0.3 bleibt unverändert.**
`BASELINE_SHA256.json` enthält die Prüfsummen dieser Basis. Zum Zurückwechseln
`../EBikeDisplay_v0_3/EBikeDisplay_v0_3.ino` hochladen. Beide Versionen teilen die
bestehenden NVS-Zähler; ein bewusster Trip-Reset gilt deshalb auch nach Rückwechsel.

## Neu

- Fahransicht füllt das Handyfenster, ohne Scrollen. Geschwindigkeit groß;
  Fahrstufe, Akku, Temperatur, Tour, Maximum, Durchschnitt, Fahrzeit und Licht klein.
  Uhrzeit oben, lokaler Gesamtzähler unten. Layout für Hoch- und Querformat.
- Zahnrad öffnet ein **separates, bei Bedarf scrollbares Einstellungsfenster**.
- Licht EIN/AUS und Fahrstufe anfordern; Uhr sekundengenau vom Handy übernehmen;
  Tourstrecke, Maximum und Fahrzeit nach Bestätigung zurücksetzen. Gesamt bleibt.
- Rückmeldung des ESP nach Befehlsausführung. CAN-Anforderungen sind weiterhin
  keine bestätigte Motorreaktion. Offline werden keine Befehle vorgemerkt oder
  automatisch erneut gesendet.
- **BLE ist Standard; WLAN wird dabei gar nicht initialisiert.**
- BMP280/BME280, OLED, Tasten, Pins und Bosch-HMI-Ablauf bleiben wie in v0.3.

## Firmware hochladen

1. `EBikeDisplay_v0_4.ino` öffnen, alle Header im selben Ordner lassen.
2. Board **ESP32C3 Dev Module**, **USB CDC On Boot: Enabled**, bisheriger Port.
3. Hochladen. Kein zusätzliches BLE-Bibliothekspaket nötig: verwendet die BLE-
   Bibliothek des installierten Arduino-ESP32 **3.3.12**.
4. Seriell 115200 Baud: `V04 ...`, beim Start `BLE OK NAME=EBike-V04 PIN=482731 WLAN=OFF`.
5. Am OLED mit Info bis zur Verbindungsseite wechseln: **BLE PIN 482731**.

Der Standard-PIN steht in `BleDashboard.h` und kann vor dem Upload geändert werden.
Schreib-/Lesezugriff auf die BLE-Attribute verlangt verschlüsselte, authentifizierte
Kopplung. Der PIN wird beim ersten Koppeln im Dialog des Handys eingegeben; er wird
nicht in die veröffentlichte Webseite eingebaut. Bei nachträglich geändertem PIN
kann es nötig sein, die alte Kopplung am Handy zu entfernen.

## Webseite / GitHub Pages

Die BLE-Firmware erzeugt kein WLAN und kann die HTML-Seite deshalb nicht selbst
ans Handy liefern. **Den Inhalt des Unterordners `web/`** auf eine HTTPS-Seite laden,
z. B. GitHub Pages. Keine Firmware-Dateien erforderlich. Alternativ enthält
`web-github-pages.zip` genau diese Webdateien.

Für ein neues GitHub-Pages-Repository:
1. `index.html`, `manifest.webmanifest`, `sw.js` und `icon.svg` ins Repository-Hauptverzeichnis laden.
2. In GitHub unter Settings → Pages die Veröffentlichung vom Branch, Ordner `/ (root)`, aktivieren.
3. Die von GitHub angezeigte HTTPS-Adresse öffnen.

Es wurde hier noch kein Repository erstellt und nichts veröffentlicht.

**Android:** HTTPS-Seite in Chrome öffnen → **Verbinden** → `EBike-V04` wählen.
**iPhone:** [Bluefy](https://apps.apple.com/us/app/bluefy-web-ble-browser/id1492822055)
installieren und dieselbe HTTPS-Seite **innerhalb von Bluefy** öffnen → Verbinden.
Safari und ein normaler Safari-Homebildschirm-Link liefern keinen Web-Bluetooth-Zugriff.
Bei Kopplungsabfrage den OLED-PIN eingeben. Danach kommen Messwerte direkt per BLE
vom ESP; GitHub erhält keine Fahrradwerte. Bluetooth und Browserberechtigungen müssen
am Handy aktiviert sein. Die BLE-Verbindung ist für eine aktive Handyansicht gedacht.

Ein Service Worker kann die Oberfläche nach dem ersten erfolgreichen Online-Aufruf
für spätere Offline-Aufrufe speichern, **sofern der verwendete Browser das unterstützt**.
Vor einer Fahrt ohne Internet einmal im gewünschten Browser testen. Bei Updates die
Seite online neu öffnen und gegebenenfalls schließen/neu öffnen. Hintergrundbetrieb,
Bildschirmsperre und iOS-Verknüpfungen sind keine garantierten BLE-Dauerverbindungen.

## Stromversorgung

BLE vermeidet den WLAN-Access-Point. Daten werden einmal pro Sekunde gelesen,
Advertising erfolgt in 0,5–1-s-Intervallen; der ESP bittet um 100–200 ms BLE-
Verbindungsintervall mit Peripheral Latency 4 (die endgültige Wahl trifft das Handy).
Der ESP bleibt wegen CAN/OLED aktiv, **kein Deep Sleep**. Eine konkrete Stromersparnis
wurde noch nicht gemessen. BLE läuft auch bei lokal dunklem OLED weiter.

Ein Bauteil mit Aufdruck „1117“ ist ein Hinweis auf einen Linearregler. Der genaue
Typ des als WH-122 bezeichneten Boards ist ohne Foto/vollständige Beschriftung
nicht bestätigt. Ein Linearregler verheizt ungefähr `(Vin - Vout) × I`:
Beispiel 12 → 3,3 V bei 0,2 A: **1,74 W**, ohne zusätzlichen Eigenverbrauch.
Eine Bluetooth-Umstellung macht eine überhitzende Versorgung nicht automatisch
geeignet. Bis das geklärt ist, das heiße Board abklemmen und für Softwaretests USB
verwenden. Für Versorgung aus 10–13 V einen geeigneten echten Buck-Schaltregler
mit ausreichender Eingangsreserve und Strombelastbarkeit vorsehen; Ausgang und
ESP-Anschlusspunkt müssen zusammenpassen.

Referenz zur Reglerfamilie (keine Identifikation des konkreten Boards):
https://www.ti.com/product/LM1117

## Pins / Bedienung unverändert

| Anschluss | Verwendung |
|---|---|
| GPIO4 / GPIO5 | CAN TX / RX |
| GPIO6 / GPIO7 | OLED + BMP/BME280 SDA / SCL |
| GPIO0 | Power kurz: lokal ein/aus; lang: neuer Startversuch |
| GPIO10 | Licht |
| GPIO20 | Info-Seiten; lang: Uhr stellen |
| GPIO3 | Fahrstufe; lang: Trip-Reset |
| Seriell `+` / `-`, `l`, `w` / `h` | Modus, Licht, Start wie zuvor |

Sensor weiterhin 3,3 V/GND und parallel zum OLED auf GPIO6/7, kein zusätzlicher Pin.
Die frühere WLAN-Infoseite zeigt in der BLE-Version Name/PIN-bezogene Verbindungsinfo
(konkret `BLE PIN ...`).

## Optionaler WLAN-Rückfall in v0.4

In `Connectivity.h` `EBIKE_USE_BLE` von **1 auf 0** setzen und erneut hochladen.
Dann wird nur WLAN gestartet; SSID **EBike-V03**, Passwort **Fahrrad03**, Adresse
**http://192.168.4.1/** bleiben absichtlich gleich. Diese Version hat dieselbe neue
Fahransicht und Einstellungen. Bluetooth läuft dann nicht parallel. Die neue
WLAN-Version reduziert das Linearregler-Wärmeproblem nicht.

## Architektur und Änderungen

- `web/index.html` ist die Quelle der Oberfläche. `python3 embed_dashboard.py`
  erzeugt daraus `DashboardPage.h` für den optionalen WLAN-Build.
- `Connectivity.h` wählt genau einen Transport. `BleDashboard.h` bzw.
  `WebDashboard.h` implementieren ihn.
- `DashboardState.h`: kurze geschützte Momentaufnahme und begrenzte Befehlsübergabe.
  BLE-/HTTP-Callbacks greifen niemals direkt auf HMI, Wire oder Statistik zu.
- `RemoteControl.h`: kleine geprüfte Befehle `light=0/1`, `mode=0..4`,
  `clock=0..86399`, `trip=reset`; Ausführung ausschließlich aus der Arduino-Schleife.
  Licht ist eine explizite Zustandsanforderung, kein blindes Toggle.
- `BleData.h`: kompaktes JSON-Array (Protokollversion 4), maximal 511 Bytes als
  GATT-Read. Read-Blob wird vom BLE-Stack erledigt; keine abgeschnittenen Notifications
  bei kleinem MTU. `web/index.html` dekodiert dieselbe Feldreihenfolge.
- Ein über 2 s alter Snapshot ist ungültig. BLE-Lese-/Schreib-Timeout führt zum
  Trennen, statt alte Werte als live weiter anzuzeigen. Keine Befehlswiederholung.
- HMI, Temperaturtreiber, CAN-Dekodierung und Tasten-Grundlogik sind unverändert.
  Die bisherigen Einschränkungen der nicht vollständig verifizierten zusätzlichen
  CAN-Werte gelten weiterhin.

## Prüfungen

Native Tests: Command-Parser einschließlich ungültiger Werte, idempotentes Licht,
Display-aus-Sperre für Fahrzeugbefehle, Uhr über Mitternacht, Trip-Reset ohne
Gesamtverlust, maximales BLE-Paket, unveränderte HMI-Regression.
Browser-Test mit echtem Chrome und simulierten HTTP-/GATT-Antworten: Layoutgrößen,
Einstellungsmenü, Befehlsbestätigung, Reset-Abbruch, fehlende Werte, BLE-Dekodierung,
Verbindung/Trennung/Wiederverbinden. Keine echte Funkverbindung simuliert.
Arduino-ESP32-Kompilierung für BLE und WLAN-Fallback. Nicht automatisch geflasht.
**Echte BLE-Kopplung mit Android/Bluefy und Stromaufnahme am Fahrrad noch testen.**

Letzter Build (Arduino-ESP32 3.3.12, ESP32C3 Dev Module, CDC an):
- BLE: 690707 Bytes Flash (52 %), 21760 Bytes statischer RAM (6 %).
- WLAN-Fallback: 1069979 Bytes Flash (81 %), 39120 Bytes statischer RAM (11 %).
- Chrome-Layout geprüft: 320×568, 360×640, 390×844, 430×932, 667×375, 844×390.
Diese Speicherwerte sind keine Messung des Stromverbrauchs oder des Laufzeit-Heaps.
