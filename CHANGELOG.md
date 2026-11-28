# Changelog / Історія змін / Änderungsprotokoll

## 2.0.0 — 2026-11-28

### 🇬🇧 English
- Ported from VB.NET (.NET 3.0) to C# / .NET Framework 4.0 — portable single EXE.
- **Fixed:** “Variable [char]”, “Const [char]”, “Variable [uint8_t]” modes generated no code.
- **Fixed:** File / Window / Help menu items (Open, Save, Minimized, Exit, Paste, Copy, Update, Contents, About) did nothing.
- **Fixed:** “Replace properties” checkboxes had no effect.
- **Fixed:** line ending appended after the last line; extra empty block when the length was a multiple of 4096; blocks could split a UTF-8 character.
- **Fixed:** tabs, control characters and `??` trigraphs were not escaped.
- **Fixed:** `String +=` code was invalid at file scope — saved `.h` files now wrap it in `name_init()`.
- **Fixed:** wrong character code for non-Latin letters (`Asc` → Unicode); crash when pasting from an empty clipboard; manual resize arithmetic; leftover test controls.
- **New:** raw literal `R"(...)"` and `Serial.print(F())` formats, block pointer table, `_len` for byte arrays, octal escaping of non-ASCII.
- **New:** identifier validation, UTF-8-aware memory counter, Arduino UNO RAM warning.
- **New:** open/save files, drag & drop, `#ifndef` guards, encoding detection.
- **New:** Decoder, Character table, Contents and About windows, UK/EN/DE interface, INI settings.

### 🇺🇦 Українська
- Перенесено з VB.NET (.NET 3.0) на C# / .NET Framework 4.0 — один portable EXE.
- **Виправлено:** режими «Variable [char]», «Const [char]», «Variable [uint8_t]» не генерували код.
- **Виправлено:** пункти меню File / Window / Help (Open, Save, Minimized, Exit, Paste, Copy, Update, Contents, About) нічого не робили.
- **Виправлено:** прапорці «Replace properties» ні на що не впливали.
- **Виправлено:** кінець рядка після останнього рядка; зайвий порожній блок при довжині, кратній 4096; розрізання символів UTF-8 між блоками.
- **Виправлено:** не екранувалися табуляція, керуючі символи та триграфи `??`.
- **Виправлено:** код `String +=` був некоректним поза функцією — у збереженому `.h` він обгортається в `name_init()`.
- **Виправлено:** неправильний код символу для кирилиці; збій при вставці з порожнього буфера; ручний розрахунок розмірів вікна; тестові елементи.
- **Нове:** формати raw-літерал `R"(...)"` і `Serial.print(F())`, таблиця покажчиків блоків, `_len` для масивів байтів, вісімкове екранування не-ASCII.
- **Нове:** перевірка імені, лічильник пам'яті з урахуванням UTF-8, попередження про RAM Arduino UNO.
- **Нове:** відкриття/збереження файлів, перетягування, захист `#ifndef`, визначення кодування.
- **Нове:** Декодер, Таблиця символів, вікна «Зміст» і «Про програму», інтерфейс UA/EN/DE, налаштування в INI.

### 🇩🇪 Deutsch
- Von VB.NET (.NET 3.0) nach C# / .NET Framework 4.0 portiert — eine portable EXE.
- **Behoben:** Die Modi „Variable [char]“, „Const [char]“, „Variable [uint8_t]“ erzeugten keinen Code.
- **Behoben:** Menüpunkte File / Window / Help (Open, Save, Minimized, Exit, Paste, Copy, Update, Contents, About) ohne Funktion.
- **Behoben:** Häkchen „Replace properties“ wirkungslos.
- **Behoben:** Zeilenende nach der letzten Zeile; leerer Zusatzblock bei Länge als Vielfaches von 4096; Zerschneiden von UTF-8-Zeichen zwischen Blöcken.
- **Behoben:** Tabulatoren, Steuerzeichen und `??`-Trigraphen wurden nicht maskiert.
- **Behoben:** `String +=`-Code war außerhalb einer Funktion ungültig — gespeicherte `.h`-Dateien kapseln ihn in `name_init()`.
- **Behoben:** falscher Zeichencode für Nicht-Latein-Zeichen; Absturz beim Einfügen aus leerer Zwischenablage; manuelle Größenberechnung; Test-Steuerelemente.
- **Neu:** Formate Raw-Literal `R"(...)"` und `Serial.print(F())`, Block-Zeigertabelle, `_len` für Byte-Arrays, oktale Maskierung von Nicht-ASCII.
- **Neu:** Namensprüfung, UTF-8-gerechter Speicherzähler, RAM-Warnung für Arduino UNO.
- **Neu:** Dateien öffnen/speichern, Drag & Drop, `#ifndef`-Guards, Kodierungserkennung.
- **Neu:** Decoder, Zeichentabelle, Fenster „Inhalt“ und „Über“, Oberfläche DE/EN/UK, INI-Einstellungen.

## 1.0.0 — 2019
- First version (VB.NET): String / const String / PROGMEM blocks. / Перша версія. / Erste Version.
