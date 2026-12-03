# Code Review – Parkhausapplikation

Entwurf zur gemeinsamen Gruppenreview. Zeilen beziehen sich auf den Ausgangscommit `23ac3e5` (Branch `testdoubles`).

| ID | Datei / Zeilen | Problem | Vorschlag | Priorität | Status |
|---|---|---|---|---|---|
| F01 | lib/Parksystem/Parksystem.cpp:35–38,47–50 | Doppelte Registrierung und Schrankenfolge | Gemeinsame private Methode | Hoch | Umgesetzt |
| F02 | lib/Parksystem/Parksystem.cpp:28,43,91 | Doppelte Kapazitätsprüfung | istParkhausVoll() | Hoch | Umgesetzt |
| F03 | lib/Parksystem/Parksystem.cpp:109–113 | Magic Numbers im Tarif | Benannte Konstanten; Ganzzahldivision beibehalten | Hoch | Umgesetzt |
| F04 | src/main.cpp:25,49,63–71,86 | Magic Numbers, Kapazität auch in Anzeige | Konstanten | Hoch | Offen: Hardwareprüfung erforderlich |
| F05 | src/main.cpp:79–110 | Eingabe und Befehlsverarbeitung in loop | Methoden extrahieren | Mittel | Offen: Hardwareprüfung erforderlich |
| F06 | src/main.cpp:83 | Unbenutzte Variable cmd | Entfernen | Niedrig | Offen: Hardwaredatei unverändert |
| F07 | src/pico1_kasse.cpp:28–102 | UART und Konsole in einer langen Funktion | Funktionen extrahieren | Mittel | Offen: Hardwareprüfung erforderlich |
| F08 | src/main.cpp:90–98; src/pico1_kasse.cpp:35–46,85–87 | Wiederholte Kennzeichen-Normalisierung | Hilfsfunktion | Mittel | Offen: Hardwareprüfung erforderlich |
| F09 | lib/Parksystem/Parksystem.cpp:9–10 | Kurzname und Magic Numbers | Sprechende Namen und Konstanten | Niedrig | Offen: Fokus auf wichtigste Änderungen |
| F10 | lib/Parksystem/Parksystem.cpp:5; lib/Parksystem/Parksystem.h:53 | Abkürzung maxKapa | Sprechenden Parameternamen verwenden | Niedrig | Offen: Fokus auf wichtigste Änderungen |

## Regression
Vor Änderungen und nach jedem der drei Code-Commits wurden die acht vorhandenen Testfunktionen mit g++ (C++11) und einem temporären assert-basierten Ersatz für die verwendeten Unity-Makros ausgeführt: jeweils 8/8 erfolgreich. Originaltests blieben unverändert. Das ist kein offizieller PlatformIO/Unity-Lauf. PlatformIO und Pico-Hardware waren nicht verfügbar. TC-10 ist nicht als eigener Test im vorhandenen Quellcode erkennbar. Auf dem eigenen Rechner `pio test -e native` und danach Hardwaretests durchführen.

## Pair Programming und Reflexion
Gruppenreview und Pair Programming sind noch von der Gruppe durchzuführen; keine Zusammenarbeit oder Hardwareprüfung wird hier behauptet. Vorschlag: Driver implementiert bzw. prüft F01, Navigator kontrolliert Reihenfolge und Testresultate; danach Rollenwechsel für F02/F03. Die vorbereiteten Commits gemeinsam nachvollziehen und bei Bedarf selbst reproduzieren.

Erleichterung: Dependency Injection, bestehende Test Doubles, getrennte Geschäftslogik. Erschwernis: Hardwareabhängigkeit und fehlender PlatformIO-Lauf in dieser Umgebung. Keine Änderung an Tarifen, Fehlermeldungen, öffentlichen Schnittstellen oder Hardwarebefehlen beabsichtigt.
