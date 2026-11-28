<p align="center"><img src="docs/icon.png" width="96" alt="See Breeze"></p>

<h1 align="center">See Breeze</h1>
<p align="center"><b>Converts plain text into string variables and constants for C/C++ and the Arduino IDE</b><br>
Portable • Windows • .NET Framework 4.0+ • no installation</p>

<p align="center">🇬🇧 English | <a href="README_UA.md">🇺🇦 Українська</a> | <a href="README_DE.md">🇩🇪 Deutsch</a></p>

![See Breeze main window](docs/screenshot_en.png)

## Why

HTML pages for ESP8266/ESP32, help texts, display menus, JSON templates, ASCII art — wrapping all of that in quotes and escaping `\`, `"` and line breaks by hand is tedious and error-prone. Paste the text into See Breeze and you get code that is ready to compile.

## Features

- **8 output formats:** `String +=`, `const String`, `char[]`, `const char[]` (optionally `PROGMEM`), `char[]` blocks in `PROGMEM` with a pointer table, `uint8_t[]` hex bytes, C++11 raw literal `R"(...)"`, and `Serial.print(F("..."))`.
- **Correct escaping:** `\`, `"`, control characters, `??` trigraphs; optional `'`, tab and non-ASCII (UTF-8 bytes as 3-digit octal `\ooo`, so a following digit is never swallowed).
- **MCU memory counter** that respects UTF-8, plus a warning when a text will not fit into the 2 KB of RAM on an Arduino UNO.
- **Decoder:** paste existing C code and get the original text back (literals, raw literals, `0x..` arrays).
- **Character table** 0–255 with C-string forms; character code box (dec/hex/UTF-8).
- Open and save files (`.h` with `#ifndef` guards, `.ino`, `.cpp`), drag and drop, automatic encoding detection (UTF-8 / UTF-16 / ANSI).
- Interface in **English, Ukrainian and German**; Contents (help) and About windows.
- **Portable:** settings are kept in `SeeBreeze.ini` next to the EXE.

## Example

Input:

```text
Hello, "World"!
Temp: 23.5 °C
```

Output (`const char[]` + `PROGMEM`):

```cpp
const char msg[] PROGMEM =
  "Hello, \"World\"!\n"
  "Temp: 23.5 °C\n";
```

Output (raw literal, for web pages on ESP):

```cpp
const char msg[] PROGMEM = R"rawliteral(Hello, "World"!
Temp: 23.5 °C
)rawliteral";
```

## Download and run

1. Download `SeeBreeze_v2.0.0_portable.zip` from [Releases](../../releases).
2. Unpack it into any folder (a USB stick works too).
3. Run `SeeBreeze.exe`.

**Requirements:** Windows 7 SP1 / 8 / 10 / 11 and .NET Framework 4.0 or newer (already included in Windows 8, 10 and 11).

> Windows SmartScreen may warn on first launch because the file is not digitally signed: click **More info → Run anyway**.

SHA-256 of `SeeBreeze.exe` (v2.0.0):
`8f37840fbdc0b9a3d58fd231f6f88c797fe0980469554207d1d6b111b10783ad`

## Package contents

| File | Description |
|---|---|
| `SeeBreeze.exe` | the program |
| `README.md`, `README_UA.md`, `README_DE.md` | this description in three languages |
| `SeeBreeze_Manual_EN.docx`, `_UA.docx`, `_DE.docx` | full user manual |
| `CHANGELOG.md` | version history |
| `LICENSE` | MIT license |

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+O` / `Ctrl+S` | open text / save code |
| `Ctrl+Shift+V` / `Ctrl+Shift+C` | paste into window 1 / copy code |
| `Ctrl+D` / `Ctrl+T` | decoder / character table |
| `F5` / `F1` | update / help |
| `Ctrl` + mouse wheel | text zoom |

## License

[MIT](LICENSE) © DDN-Research — <https://github.com/DDN-Research>
