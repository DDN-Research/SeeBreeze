<p align="center"><img src="docs/icon.png" width="96" alt="See Breeze"></p>

<h1 align="center">See Breeze</h1>
<p align="center"><b>Wandelt normalen Text in String-Variablen und -Konstanten für C/C++ und die Arduino IDE um</b><br>
Portabel • Windows • .NET Framework 4.0+ • ohne Installation</p>

<p align="center"><a href="README.md">🇬🇧 English</a> | <a href="README_UA.md">🇺🇦 Українська</a> | 🇩🇪 Deutsch</p>

![Hauptfenster von See Breeze](docs/screenshot_de.png)

## Wozu

HTML-Seiten für ESP8266/ESP32, Hilfetexte, Display-Menüs, JSON-Vorlagen, ASCII-Grafik — all das von Hand in Anführungszeichen zu setzen und `\`, `"` sowie Zeilenumbrüche zu maskieren, ist mühsam und fehleranfällig. Text in See Breeze einfügen — und kompilierfertigen Code erhalten.

## Funktionen

- **8 Ausgabeformate:** `String +=`, `const String`, `char[]`, `const char[]` (optional `PROGMEM`), `char[]`-Blöcke in `PROGMEM` mit Zeigertabelle, `uint8_t[]` als Hex-Bytes, C++11-Raw-Literal `R"(...)"` und `Serial.print(F("..."))`.
- **Korrekte Maskierung:** `\`, `"`, Steuerzeichen, `??`-Trigraphen; optional `'`, Tabulator und Nicht-ASCII (UTF-8-Bytes als dreistellige Oktalcodes `\ooo`, eine folgende Ziffer wird also nie mitgelesen).
- **MCU-Speicherzähler** mit UTF-8-Berücksichtigung und Warnung, wenn ein Text nicht in die 2 KB RAM eines Arduino UNO passt.
- **Decoder:** vorhandenen C-Code einfügen und den Originaltext zurückerhalten (Literale, Raw-Literale, `0x..`-Arrays).
- **Zeichentabelle** 0–255 mit C-String-Darstellung; Zeichencode-Feld (dez/hex/UTF-8).
- Dateien öffnen und speichern (`.h` mit `#ifndef`-Guards, `.ino`, `.cpp`), Drag & Drop, automatische Kodierungserkennung (UTF-8 / UTF-16 / ANSI).
- Oberfläche auf **Deutsch, Englisch und Ukrainisch**; Fenster „Inhalt“ (Hilfe) und „Über“.
- **Portabel:** Einstellungen liegen in `SeeBreeze.ini` neben der EXE.

## Beispiel

Eingabe:

```text
Hello, "World"!
Temp: 23.5 °C
```

Ausgabe (`const char[]` + `PROGMEM`):

```cpp
const char msg[] PROGMEM =
  "Hello, \"World\"!\n"
  "Temp: 23.5 °C\n";
```

Ausgabe (Raw-Literal, für Webseiten auf ESP):

```cpp
const char msg[] PROGMEM = R"rawliteral(Hello, "World"!
Temp: 23.5 °C
)rawliteral";
```

## Herunterladen und starten

1. `SeeBreeze_v2.0.0_portable.zip` unter [Releases](../../releases) herunterladen.
2. In einen beliebigen Ordner entpacken (auch USB-Stick).
3. `SeeBreeze.exe` starten.

**Voraussetzungen:** Windows 7 SP1 / 8 / 10 / 11 und .NET Framework 4.0 oder neuer (in Windows 8, 10 und 11 enthalten).

> Beim ersten Start kann Windows SmartScreen warnen, weil die Datei nicht digital signiert ist: **Weitere Informationen → Trotzdem ausführen**.

SHA-256 von `SeeBreeze.exe` (v2.0.0):
`8f37840fbdc0b9a3d58fd231f6f88c797fe0980469554207d1d6b111b10783ad`

## Paketinhalt

| Datei | Beschreibung |
|---|---|
| `SeeBreeze.exe` | das Programm |
| `README.md`, `README_UA.md`, `README_DE.md` | diese Beschreibung in drei Sprachen |
| `SeeBreeze_Manual_DE.docx`, `_EN.docx`, `_UA.docx` | vollständiges Benutzerhandbuch |
| `CHANGELOG.md` | Versionsgeschichte |
| `LICENSE` | MIT-Lizenz |

## Tastenkürzel

| Tasten | Aktion |
|---|---|
| `Strg+O` / `Strg+S` | Text öffnen / Code speichern |
| `Strg+Umschalt+V` / `Strg+Umschalt+C` | in Fenster 1 einfügen / Code kopieren |
| `Strg+D` / `Strg+T` | Decoder / Zeichentabelle |
| `F5` / `F1` | aktualisieren / Hilfe |
| `Strg` + Mausrad | Text-Zoom |

## Lizenz

[MIT](LICENSE) © DDN-Research — <https://github.com/DDN-Research>
