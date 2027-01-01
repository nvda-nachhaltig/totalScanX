# totalScanX – Handbuch

Version 2027.01.01 · Copyright © Rainer Brell

**Papier auflegen, Leertaste drücken, lesen.** So einfach kommt Gedrucktes mit totalScanX zu Ihnen: der Brief vom Amt, die Rechnung, das Lieblingsrezept oder ein ganzes Buch. totalScanX ist für blinde und sehbehinderte Menschen gemacht und lässt sich vollständig mit der Tastatur bedienen. Liegt das Blatt auf dem Kopf, dreht das Programm es von selbst richtig herum.

Für die Erkennung des Textes haben Sie die Wahl: **Tesseract OCR**, die in Windows eingebaute **Windows-Texterkennung** oder die **KI** auf Ihrem eigenen Rechner. Tesseract ist gründlich, die Windows-Texterkennung besonders schnell, und die KI liest auch schwierige Vorlagen und Handschrift. Welche Erkennung verwendet wird, legt das gewählte Profil fest.

### Das Glanzstück: die KI auf Ihrem eigenen Rechner

Auf Wunsch richtet totalScanX eine künstliche Intelligenz direkt auf Ihrem Computer ein. Ohne Konto, ohne Abo, und Ihre Briefe werden dafür nicht ins Internet geschickt. Damit können Sie:

- **Post in Sekunden verstehen:** F3 nennt Absender, Datum, Art des Schreibens, Betrag und Frist.
- **Den Text einfach fragen:** „Bis wann muss ich kündigen?“ Mit F2 stellen Sie Ihre Frage, und die KI sucht die Antwort im Text.
- **Langes kurz machen:** Zusammenfassen, in Stichpunkte fassen, in leichter Sprache erklären oder zwischen Deutsch und Englisch übersetzen. Auch eigene Anweisungen sind möglich.
- **Schwierige Vorlagen lesen:** Beim Profil „Erfassen mit KI“ liest die KI die gescannte Seite selbst. Das hilft oft, wenn die normale Texterkennung nicht weiterkommt.
- **Handschrift lesen:** Die Grußkarte, der Einkaufszettel oder eine handschriftliche Notiz: Mit „Erfassen mit KI“ liest totalScanX auch Handgeschriebenes, was die normale Texterkennung nicht kann.

Auch eine KI kann sich irren. Prüfen Sie wichtige Beträge und Fristen deshalb im Originaltext.

### Und das steckt noch drin

- **Hörbuch selbst gemacht:** F8 macht aus Ihrem Dokument eine MP3-Datei für Telefon oder Abspielgerät, für das Sofa, den Zug oder den Spaziergang.
- **Lesezeichen:** Mit Strg+F9 merken Sie sich eine Stelle, mit F9 sind Sie wieder dort, auch im dicksten Buch.
- **Korrekturwörterbuch:** Wird ein Wort immer wieder falsch erkannt, tragen Sie es einmal ein. Ab dann verbessert totalScanX es bei jedem Scan. Das Wörterbuch können Sie auch an Freunde weitergeben.
- **Alles wiederfinden:** F7 durchsucht alle gespeicherten Dokumente auf einmal. Wo war noch gleich der Garantieschein?
- **Kopierer und Großdruck:** Das Profil „Kopie drucken“ macht aus Scanner und Drucker einen Kopierer. Text druckt totalScanX auf Wunsch in großer Schrift.
- **Scannen auf Knopfdruck:** Hat Ihr Scanner passende Tasten, starten Sie damit direkt Ihr Lieblingsprofil.

### Gut zu wissen

Ein Dokument besteht aus Seiten; jede Seite hat einen Text und auf Wunsch das gescannte Originalbild. Wie eine Seite erfasst und erkannt wird, bestimmt das aktive **Profil**. Zum Vorlesen am Bildschirm ist ein Screenreader wie NVDA gedacht; eine eigene Sprachausgabe hat das Programm dafür nicht.

Viel Freude beim Entdecken!

---

## Inhalt

Mit den Links springen Sie direkt zum Kapitel. Im Handbuch (F1) bewegt sich der Fokus dabei auf die Überschrift des Kapitels; der Screenreader liest dort weiter.

- [1. Voraussetzungen, Installation und Deinstallation](#1-voraussetzungen-installation-und-deinstallation)
  - [Installation: totalScanX zum Laufen bringen](#installation-totalscanx-zum-laufen-bringen)
  - [Deinstallation](#deinstallation)
- [2. Programmstart](#2-programmstart)
- [3. Das Hauptfenster](#3-das-hauptfenster)
  - [Nur-Lese- und Bearbeitungsmodus](#nur-lese--und-bearbeitungsmodus)
- [4. Seiten erfassen](#4-seiten-erfassen)
  - [Windows-Texterkennung](#windows-texterkennung)
  - [Handschrift lesen](#handschrift-lesen)
  - [Qualitätsmeldung bei unsicherer Erkennung](#qualitätsmeldung-bei-unsicherer-erkennung)
  - [Neu erkennen](#neu-erkennen)
- [5. Profile](#5-profile)
  - [Standard-Profile](#standard-profile)
  - [Profil-Einstellungen (Liste)](#profil-einstellungen-liste)
  - [Registerkarte „Erfassen“ (Strg+Tab wechselt die Registerkarte)](#registerkarte-erfassen-strgtab-wechselt-die-registerkarte)
  - [Registerkarte „Verarbeitung“](#registerkarte-verarbeitung)
  - [Registerkarte „Kopie“](#registerkarte-kopie)
- [6. Mehrseitenerfassung](#6-mehrseitenerfassung)
- [7. Dokumente und Dateien](#7-dokumente-und-dateien)
  - [Vorschlag für den Dateinamen](#vorschlag-für-den-dateinamen)
  - [In allen Dokumenten suchen (F7)](#in-allen-dokumenten-suchen-f7)
  - [Als Hörfassung speichern (F8)](#als-hörfassung-speichern-f8)
- [8. Bearbeiten](#8-bearbeiten)
- [9. Navigation und Lesezeichen](#9-navigation-und-lesezeichen)
- [10. Ansicht](#10-ansicht)
- [11. Schnellfunktionen und Scannertasten](#11-schnellfunktionen-und-scannertasten)
- [12. Einstellungen](#12-einstellungen)
  - [Lokale KI](#lokale-ki)
- [13. Handbuch, Über und Updates](#13-handbuch-über-und-updates)
- [14. Protokolldatei](#14-protokolldatei)
- [15. Scanner: WIA und TWAIN](#15-scanner-wia-und-twain)
- [16. Tastenübersicht](#16-tastenübersicht)
- [17. Fehlersuche](#17-fehlersuche)
- [Änderungsverlauf](#änderungsverlauf)

---

## 1. Voraussetzungen, Installation und Deinstallation

- Windows 10 oder 11.
- Ein Scanner, der sich über **WIA** (Windows-Bilderfassung) oder **TWAIN** meldet.
- Texterkennung: **Tesseract OCR**. Fehlt es, bietet das Programm beim Start an, es in den Ordner von totalScanX zu laden (Internetverbindung nötig, keine Administratorrechte).
- Optional: lokale KI für das Profil „Erfassen mit KI“. Die Einrichtung erfolgt beim Programmstart oder später über Einstellungen > Lokale KI installieren.

### Installation: totalScanX zum Laufen bringen

**totalScanX.exe ist keine Installationsdatei, sondern schon das fertige Programm.** Es gibt keinen Installationsassistenten: Sie legen die Datei in einen Ordner und starten sie von dort. So geht es Schritt für Schritt:

1. **Ordner anlegen:** Legen Sie einen festen Ordner für totalScanX an, zum Beispiel **C:\totalScanX**. Dafür sind keine Administratorrechte nötig. Nehmen Sie nicht den Ordner Downloads, den Desktop oder einen Ordner, den Sie öfter aufräumen: totalScanX legt neben sich weitere Ordner an, die dort bleiben müssen (siehe unten).
2. **Datei verschieben:** Verschieben Sie die heruntergeladene Datei **totalScanX.exe** aus dem Ordner Downloads in diesen Ordner. Im Explorer: Datei markieren, Strg+X, in den neuen Ordner wechseln, Strg+V.
3. **Starten:** Drücken Sie im Explorer auf totalScanX.exe die Eingabetaste.
4. **Warnung von Windows beim ersten Start:** Weil totalScanX ein kleines privates Projekt ohne kostenpflichtige Signatur ist, zeigt Windows beim ersten Start oft die Meldung „Der Computer wurde durch Windows geschützt“. Wählen Sie dann **Weitere Informationen** und danach **Trotzdem ausführen**. Auch der Browser fragt beim Herunterladen manchmal nach, ob die Datei behalten werden soll; wählen Sie dort „Beibehalten“. Die Meldung von Windows kommt nur beim ersten Start.
5. **Erster Start:** totalScanX führt Sie durch die Einrichtung. Fehlt die Texterkennung Tesseract OCR, bietet es an, sie zu laden (mit den Sprachpaketen etwa 70 MB). Sie kommt in den Ordner von totalScanX; Administratorrechte sind dafür nicht nötig. Danach fragt es, ob die lokale KI eingerichtet werden soll; das können Sie auch später nachholen. Mehr dazu in Abschnitt 2.
6. **Bequem starten:** Ab dem zweiten Start bietet totalScanX an, einen Eintrag im Startmenü, eine Verknüpfung auf dem Desktop und ein Tastenkürzel (vorgegeben Strg+Alt+T) anzulegen. Dann müssen Sie den Ordner nicht mehr öffnen.

Updates installiert totalScanX selbst: Es ersetzt die Programmdatei am selben Ort, Einstellungen, Ordner und Verknüpfungen bleiben erhalten.

Neben der Programmdatei legt totalScanX bei Bedarf Ordner an, die zum Programm gehören und **nicht gelöscht** werden sollten: **tesseract** (die Texterkennung Tesseract OCR), **OCRData** (Sprachdaten der Texterkennung), **ollama** (lokale KI mit ihren Modellen) und **nvda** (Hilfsdatei für die direkten NVDA-Ansagen). Wird einer davon gelöscht, lädt das Programm den Inhalt bei Bedarf erneut aus dem Internet.

Ihre Einstellungen speichert totalScanX im Ordner **%APPDATA%\totalScanX**, Ihre Dokumente standardmäßig im Ordner **Dokumente\totalScanX**.

### Deinstallation

Da totalScanX nicht installiert wird, erscheint es nicht in der Liste der installierten Apps von Windows. So entfernen Sie es vollständig:

1. **In totalScanX alles austragen:** Wählen Sie **Hilfe > totalScanX entfernen vorbereiten**. totalScanX trägt dann alles aus, was es in Windows eingerichtet hat: die Verknüpfung für tsx-Dateien, den Eintrag im Startmenü, die Verknüpfung auf dem Desktop und die Scannertasten bei Windows. Für die Scannertasten fragt Windows nach Ihrer Zustimmung, und der Scanner muss dafür angeschlossen und eingeschaltet sein. Danach öffnet sich der Programmordner im Explorer, und totalScanX wird beendet. Klappt etwas nicht, nennt totalScanX es und bleibt geöffnet, damit Sie es noch einmal versuchen können.

    Von Hand geht es so: Einstellungen > Allgemeine Einstellungen, Registerkarte „Allgemein“: die Kontrollfelder „tsx-Dateien mit totalScanX öffnen“, „Eintrag im Startmenü für totalScanX“ und „Verknüpfung auf dem Desktop für totalScanX“ abwählen und mit OK bestätigen; Registerkarte „Scannertasten“: mit **Bei Windows austragen** austragen, falls die Tasten eingetragen waren. Danach totalScanX beenden.

2. **totalScanX beenden**, falls es noch läuft (Alt+F4).
3. **Programmordner löschen:** den Ordner mit totalScanX.exe samt den Ordnern tesseract, OCRData, ollama und nvda, der Protokolldatei totalScanX.log und gegebenenfalls „totalScanX Handbuch.html“. Allein der Ordner ollama kann mit der lokalen KI rund 8 GB groß sein. Meldet Windows, dass eine Datei noch verwendet wird, starten Sie den Computer neu und löschen danach.
4. **Einstellungen löschen:** Windows+R drücken, **%APPDATA%** eingeben, Eingabe, und dort den Ordner **totalScanX** löschen.
5. **Ihre Dokumente:** Der Ordner Dokumente\totalScanX enthält Ihre gespeicherten Dokumente. Löschen Sie ihn nur, wenn Sie sie nicht mehr brauchen.
6. **Tesseract OCR deinstallieren** (nur, wenn es in Windows installiert ist und kein anderes Programm es braucht). Normalerweise liegt Tesseract OCR im Ordner von totalScanX und ist mit Schritt 3 schon gelöscht. Bis Version 2026.12.20 hat totalScanX es dagegen in Windows installiert. Dann lässt es sich wie jede andere App entfernen:
    - **Über Windows:** Windows+I drücken, „Apps“ wählen, dann „Installierte Apps“ (unter Windows 10 „Apps und Features“). Im Suchfeld **Tesseract** eingeben, den Eintrag „Tesseract-OCR“ wählen und **Deinstallieren**. Windows fragt nach Administratorrechten.
    - **Für Fortgeschrittene über winget:** Eine Eingabeaufforderung oder PowerShell öffnen und eingeben:

        `winget uninstall --id UB-Mannheim.TesseractOCR -e`

        winget fragt bei Bedarf selbst nach Administratorrechten.

## 2. Programmstart

Auf langsameren Computern dauert der Start einige Sekunden, bis das Fenster erscheint. Starten Sie totalScanX in dieser Zeit erneut, öffnet sich kein zweites Programm: NVDA sagt „totalScanX startet bereits. Bitte einen Moment warten.“, und sobald das Fenster da ist, kommt es nach vorn. Ein Start, während totalScanX schon läuft, holt einfach das laufende Fenster nach vorn und sagt „totalScanX läuft bereits.“

1. totalScanX startet auch ohne Scanner. Sie können also jederzeit eine gespeicherte Datei öffnen und bearbeiten, Bilder und PDF-Dateien mit der Texterkennung oder der KI erkennen lassen, eine Hörfassung erstellen oder das Handbuch lesen, auch wenn kein Scanner angeschlossen oder eingeschaltet ist.
2. Nach Scannern sucht das Programm beim Start im Hintergrund über WIA und TWAIN. Der Start wartet nicht darauf, und es erscheint dabei keine Frage. Ist der zuletzt benutzte Scanner da, wird er ohne Rückfrage verwendet; gibt es noch keinen zuletzt benutzten Scanner und genau einen gefundenen, wird dieser verwendet. Ist kein Scanner bereit, steht in der Statusleiste „kein Scanner bereit“. Ist die Suche fertig und kein Startdialog mehr offen, meldet totalScanX einmal, wie es steht: **„Scanner LiDE 400 (WIA) ist bereit.“** oder **„Kein Scanner aktiv.“** Die Meldung steht in der Statusleiste und kommt über Sprache und Braille, wenn NVDA Meldungen direkt sprechen darf (Abschnitt 12). Sie wartet, bis NVDA das Fenster vorgelesen hat. Wird gleich nach dem Start schon gescannt, etwa über eine Scannertaste, entfällt sie.
3. **Erst beim Scannen** wird der Scanner wirklich gebraucht. Ist er dann nicht bereit, sucht totalScanX erneut (Ansage „Scanner wird gesucht“). Fehlt der zuletzt benutzte Scanner, aber ein anderer ist da, fragt ein Auswahldialog, welcher verwendet werden soll; die Wahl wird gemerkt. Wird gar kein Scanner gefunden, erscheint die Meldung **„Kein Scanner gefunden“** mit einer kurzen Prüfliste (Kabel, Einschalten, Transportsicherung, Treiber, andere Scanprogramme). Mit **Erneut suchen** wird neu gesucht, mit **Abbrechen** arbeiten Sie ohne Scanner weiter; das Programm bleibt offen. Meldet der Scanner beim Scannen einen Fehler, etwa weil er inzwischen ausgeschaltet wurde, sucht totalScanX vor dem nächsten Scan ebenfalls neu. Scanner erscheinen mit ihrer Schnittstelle, zum Beispiel „LiDE 400 (WIA)“.
4. **Tesseract OCR:** Danach prüft das Programm, ob die Texterkennung Tesseract OCR vorhanden ist. Fehlt sie, fragt es, ob sie jetzt geladen werden soll (mit den Sprachpaketen etwa 70 MB). Tesseract OCR kommt in den Ordner **tesseract** neben totalScanX.exe; in Windows wird nichts installiert, und **Administratorrechte sind nicht nötig**. Ist Tesseract OCR auf dem Computer schon installiert, benutzt totalScanX dieses, und es wird nichts geladen. Wählen Sie **Beenden** oder klappt das Laden nicht, schließt sich das Programm, denn ohne Tesseract OCR kann totalScanX nicht arbeiten. Fehlen nur die Sprachpakete Deutsch und Englisch, werden sie automatisch geladen.
5. **Lokale KI:** Ist die lokale KI noch nicht installiert, fragt das Programm, ob sie installiert werden soll. Sie benötigt etwa 8 GB Speicherplatz; das Programm prüft vor der Frage, ob so viel frei ist, und nennt den freien Platz. Die Frage nennt die Vorteile gegenüber einer Online-KI (Ihre Dokumente bleiben auf Ihrem Computer, nach der Installation ist keine Internetverbindung nötig, kein Konto, keine Kosten) und den Nachteil, dass die Verarbeitung etwas länger dauern kann. Wählen Sie **Später**, startet das Programm trotzdem; die Frage kommt dann nicht mehr, und die KI lässt sich jederzeit über **Einstellungen > Lokale KI installieren** nachinstallieren. Ist zu wenig Platz frei, weist das Programm darauf hin.
6. **Scannertasten:** Hat der Scanner Tasten (WIA), fragt das Programm beim ersten Scan mit diesem Scanner (oder nach der Wahl in der Geräteauswahl) einmalig, ob sie mit Profilen belegt werden sollen, und öffnet bei „Belegen“ gleich die Auswahl. Danach bietet es an, sich bei Windows für die Tasten einzutragen (Abschnitt 11). Die Belegung lässt sich später unter Einstellungen > Allgemeine Einstellungen > Scannertasten ändern.
7. Ist die automatische Update-Prüfung eingeschaltet und besteht eine Internetverbindung, prüft das Programm auf eine neuere Version (siehe Abschnitt 13).
8. Läuft der Screenreader NVDA und wurde noch nicht entschieden, fragt das Programm, ob es eine kleine Hilfsdatei laden soll, damit NVDA wichtige Meldungen direkt sprechen kann (siehe Abschnitt 12).
9. **totalScanX ist bereit:** Sind beim ersten Start alle Fragen beantwortet und alle Einrichtungen abgeschlossen, erscheint einmalig die Meldung „totalScanX ist bereit“. Sie nennt Ihren Scanner (oder dass zurzeit keiner bereit ist) und das aktive Profil und fasst den Einstieg zusammen: Seite auflegen und mit der **Leertaste** oder **F4** erfassen, Esc bricht ab, Strg+Bild ab und Strg+Bild auf blättern, Strg+S speichert, Strg+E schaltet den Bearbeitungsmodus, Alt öffnet die Menüleiste, **F1** öffnet das Handbuch. Nach **OK** stehen Sie im Hauptfenster und können sofort erfassen. Die Meldung kommt danach nicht mehr von selbst; Sie finden sie jederzeit unter **Hilfe > Erste Schritte**.
10. **Verknüpfungen:** Ab dem zweiten Start fragt totalScanX einmalig, ob es Verknüpfungen anlegen soll: einen Eintrag im Startmenü (Windows-Taste drücken, „totalScanX“ tippen, Eingabe) und eine Verknüpfung auf dem Desktop. Dazu wählen Sie ein Tastenkürzel, vorgegeben ist Strg+Alt+T. Damit starten Sie totalScanX von überall; läuft es schon, holt das Tastenkürzel das Fenster nach vorn. Gibt es schon eine Verknüpfung namens totalScanX, fragt das Programm nicht. Wählen Sie „Nicht jetzt“, kommt die Frage nicht wieder; Sie können die Verknüpfungen jederzeit unter Einstellungen > Allgemeine Einstellungen anlegen. Liegt totalScanX im Ordner Downloads, auf dem Desktop oder in einem Ordner für temporäre Dateien, weist die Frage darauf hin: Wird dieser Ordner aufgeräumt, funktioniert die Verknüpfung nicht mehr. Legen Sie totalScanX dann besser vorher in einen festen Ordner, zum Beispiel C:\totalScanX, zusammen mit den Ordnern OCRData, ollama und nvda. Verschieben Sie totalScanX später, passt das Programm beim nächsten Start seine Verknüpfungen von selbst an.

Ist die Protokolldatei eingeschaltet (Einstellungen > Allgemeine Einstellungen, Standard: aus, oder Start mit dem Parameter `-log`), wird beim Start hineingeschrieben, welches Betriebssystem (32/64 Bit) läuft und welche Scanner über welche Schnittstelle gefunden wurden (siehe Abschnitt 14).

## 3. Das Hauptfenster

- **Textfeld** (Dokumenttext): zeigt den Text der aktuellen Seite.
- **Originalansicht**: das gescannte Bild der Seite (Strg+Umschalt+V wechselt hin und her).
- **Statusleiste** mit zwei Feldern. Links: „Seite 2 von 7“ (bei eigener Seitenzahl zusätzlich „Seitenzahl 10“). Rechts: Modus, Wörter, aktives Profil oder die letzte Meldung. Der Screenreader liest die Statusleiste mit seiner Statusleisten-Taste (NVDA: Einfügen+Ende).
- **Titelzeile**: Programmname, Dokumentname und ein Stern bei ungespeicherten Änderungen.

### Nur-Lese- und Bearbeitungsmodus

Das Programm startet im **Nur-Lese-Modus**: Der Text lässt sich lesen und markieren, aber nicht ändern, und die **Leertaste erfasst eine Seite**. Mit **Strg+E** wechseln Sie in den **Bearbeitungsmodus**. Dort gibt es Bearbeitungsfunktionen wie Ausschneiden, Einfügen, Seitenumbrüche und Ersetzen; die Leertaste schreibt ein Leerzeichen, erfasst wird dann nur mit F4. Soll das Programm immer im Bearbeitungsmodus starten: Einstellungen > Allgemeine Einstellungen.

## 4. Seiten erfassen

- F4 (im Nur-Lese-Modus auch Leertaste), Seite erfassen
- Strg+Umschalt+F4, Erfassen und aktuelle Seite ersetzen
- Menü Erfassen > Erfassen und neue Seite einfügen, neue Seite vor oder nach der aktuellen einfügen
- Menü Erfassen > Neu erkennen, Seite oder ganzes Dokument neu erkennen
- Alt+S, A (Menü Erfassen > Ausrichtung der eingelegten Seite prüfen), sagt an, wie die Seite im Scanner liegt
- Strg+Umschalt+Y, Spalten erkennen ein/aus (vorübergehend)
- Menü Erfassen > Doppelseite in zwei Seiten teilen, ein- oder ausschalten (vorübergehend)
- Strg+Umschalt+F3, Schnellvorschau (nur der obere Teil, eigenes Dokument)

Ablauf eines Scans: Das Programm sagt den Namen des Profils an, scannt, richtet die Seite automatisch aus (0/90/180/270 Grad), erkennt den Text und fügt die Seite ins Dokument ein. Während des Scans erscheint kein Dialog; das Programm arbeitet unsichtbar im Hintergrund und nimmt in dieser Zeit keine Eingaben an, außer **Esc: Das bricht die Erfassung ab**. Damit Sie hören, dass das Programm arbeitet, ertönt alle 3 Sekunden ein kurzer Arbeitston (wenn im Profil „Signalton beim Start und Arbeitston während der Erfassung“ eingeschaltet ist), und die Statusleiste zeigt den aktuellen Schritt. Dauert es länger als 15 Sekunden, etwa beim Profil „Erfassen mit KI“, sagt das Programm alle 15 Sekunden an, was gerade geschieht, zum Beispiel „Die KI schreibt den Text: 60 Prozent. Noch etwa 8 Sekunden.“ (Voraussetzung für die Ansage: direkte NVDA-Ansagen sind eingeschaltet). Ein laufender Scanvorgang des Geräts selbst wird noch zu Ende geführt, bevor der Abbruch wirkt. Am Ende ertönt ein Signal und die Statusleiste meldet das Ergebnis. Je nach Profil springt der Cursor auf die neue Seite oder bleibt an der alten Stelle.

Ist die gescannte Seite leer (zum Beispiel weil nichts aufliegt, auch bei offenem Deckel), sagt das Programm gleich nach dem Scan „Leere Seite.“, ohne erst Text zu erkennen oder die KI zu fragen. Bei einer einzelnen Seite wird dann nichts eingefügt. Im Mehrseitenmodus bleibt eine leere Seite (etwa in einem Buch) als leere Seite im Dokument, außer im Profil ist „Leere Seiten verwerfen“ eingeschaltet. Ist eine Seite nicht leer, aber es wird kein Text darauf erkannt (zum Beispiel nur ein Bild), wird sie eingefügt und das Programm sagt „Kein Text erkannt.“

„Ausrichtung der eingelegten Seite prüfen“ läuft genauso im Hintergrund: Das Programm sagt „Ausrichtung wird geprüft.“, scannt ohne Dialog (Esc bricht ab) und sagt am Ende, wie die Seite liegt: richtig ausgerichtet, auf dem Kopf oder seitwärts. Liegt keine Seite mit Text auf dem Scanner, sagt es das.

Tipp: Kleine Bücher quer auflegen und „Doppelseite in zwei Seiten teilen“ einschalten; dann werden beide Seiten getrennt abgelegt.

### Windows-Texterkennung

Statt mit Tesseract kann totalScanX Text auch mit der Texterkennung erkennen, die in Windows 10 und 11 eingebaut ist. Sie ist sehr schnell (eine Seite in weniger als einer Sekunde) und lässt sich von Kritzeleien und Handschrift weniger zu Zeichensalat verleiten; Handschrift selbst liest sie aber ebenso wenig wie Tesseract. Dafür gibt es das Profil **Erfassen mit Windows-Texterkennung**. In jedem eigenen Profil lässt sie sich auf der Registerkarte „Verarbeitung“ unter „Erkennung“ wählen, und für geöffnete Bilder und PDF-Dateien unter Einstellungen > Allgemeine Einstellungen.

Gut zu wissen:
- Sie liest die Sprachen, für die Windows die Texterkennung installiert hat. Sie kommt mit dem Sprachpaket der jeweiligen Sprache; für Deutsch und Englisch ist sie meist schon da. Fehlt eine Sprache, sagt totalScanX vor dem Scan, wo man sie in Windows hinzufügt (Einstellungen > Zeit und Sprache > Sprache und Region, bei der Sprache „Sprachoptionen“, dort „Optische Zeichenerkennung“).
- Gelesen wird mit der ersten Erkennungssprache, die Windows kennt; eine zweite Sprache wird nicht zusätzlich geprüft.
- Wie sicher ein Wort erkannt wurde, meldet die Windows-Texterkennung nicht. Die Qualitätsmeldung bei unsicherer Erkennung und das Kennzeichnen unsicherer Wörter gibt es deshalb nur mit Tesseract. Die Reihenfolge von Spalten legt Windows selbst fest.
- Die Lage der Seite (gedreht oder auf dem Kopf) erkennt weiterhin Tesseract; auch das durchsuchbare PDF erzeugt weiterhin Tesseract.

### Handschrift lesen

Die normale Texterkennung (Tesseract) ist für gedruckten Text gemacht; bei Handschrift liefert sie meist nur Buchstabensalat. Die lokale KI erkennt dagegen auch Handgeschriebenes, zum Beispiel Grußkarten, Notizen, Einkaufszettel oder handschriftliche Ergänzungen in einem Formular.

So geht es: Wählen Sie das Profil **Erfassen mit KI** (Menü Erfassen > Profil) und erfassen Sie die Seite wie gewohnt mit F4 oder der Leertaste. Ist eine Seite schon mit einem anderen Profil erfasst und das Originalbild gespeichert, wählen Sie das Profil „Erfassen mit KI“ und dann Menü Erfassen > Neu erkennen; die Seite muss dafür nicht neu aufgelegt werden. Voraussetzung ist die eingerichtete lokale KI (Abschnitt 12, Lokale KI).

**Breite Seiten mit Spalten**, zum Beispiel Speisekarten, Faltblätter, Zeitschriften oder Seiten im Querformat, teilt totalScanX für die KI in mehrere Teile: an den Lücken zwischen den Spalten und zwischen Fotos, Bildunterschriften und Text. Gelesen wird von oben nach unten und von links nach rechts. Leere Ränder und Schnittmarken der Druckerei lässt totalScanX weg. Die Zwischenansagen nennen den Teil, etwa „Die KI schreibt Teil 2 von 5“. Eine Zeitschriftenseite mit mehreren Spalten dauert so ohne schnelle Grafikkarte gut eine Minute, eine große Speisekarte zwei bis drei Minuten, je nach Rechner auch länger. Auf Fotos schreibt die KI manchmal einzelne Wörter, die dort gar nicht stehen. Wiederholt die KI immer wieder dieselben Zeilen, bricht totalScanX diesen Teil ab und streicht die Wiederholungen.

**Wenn die KI sich festfährt:** Bei manchen Seiten, vor allem mit großen Fotos, schreibt die KI endlos dasselbe Zeichen. totalScanX liest die Stelle dann von selbst noch bis zu zweimal mit leicht verändertem Bild; das dauert etwas länger. Gelingt es auch dann nicht, meldet das Programm, dass der Text vermutlich unvollständig ist.

**Wichtig:** Die KI kann Zeilen auslassen oder Preise und Kennzeichen für Allergene falsch lesen. Prüfen Sie wichtige Angaben deshalb am Original oder erfassen Sie die Seite zusätzlich mit „Erfassen und lesen“. Bei PDF-Dateien mit Textebene ist der Text, der gleich beim Öffnen erscheint, der zuverlässigste; Strg+Z holt ihn nach dem Neu erkennen zurück.

Wie gut das klappt, hängt von der Schrift ab: Deutliche, ordentliche Handschrift wird meist gut gelesen, eine eilige oder sehr verschnörkelte Schrift dagegen nur teilweise oder fehlerhaft. Eine Auflösung von 300 dpi und eine gerade aufgelegte Seite helfen. Prüfen Sie wichtige Angaben wie Namen, Telefonnummern und Beträge, etwa indem Sie eine sehende Person gegenlesen lassen.

### Qualitätsmeldung bei unsicherer Erkennung

Liegt eine Seite schief, ist sie abgeschnitten oder schlecht gedruckt, entsteht oft unbrauchbarer Text. Damit Sie das nicht erst beim Zuhören merken, meldet das Programm nach der Texterkennung, wenn die Erkennung unsicher war, zum Beispiel: „Die Erkennung ist unsicher (Sicherheit 42 Prozent).“ Reicht Text bis an den Bildrand, kommt der Hinweis dazu, dass die Seite vermutlich abgeschnitten ist oder nicht ganz aufliegt.

Ist die lokale KI eingerichtet, fragt das Programm, ob sie die Seite neu lesen soll (Schaltflächen **Mit KI neu lesen** und **So lassen**). Die KI liest dann dasselbe gescannte Bild noch einmal; Sie müssen die Seite nicht neu auflegen. Das dauert etwa eine halbe Minute; Esc bricht ab, der bisherige Text bleibt dann erhalten. Ohne lokale KI und bei der Mehrseitenerfassung warnt das Programm nur und gibt den Tipp, die Seite gerade und vollständig aufzulegen. Das Verhalten lässt sich je Profil einstellen (Registerkarte „Verarbeitung“). Die Meldung gibt es nur bei der Texterkennung mit Tesseract, nicht bei „Erfassen mit KI“.

### Neu erkennen

Gefällt die Qualität nicht, kann die Seite (oder das ganze Dokument) aus dem gespeicherten Originalbild neu erkannt werden. Voraussetzung: Im Profil war „Gescanntes Bild zur Seite speichern (Originalansicht)“ eingeschaltet. Bei geöffneten PDF- und Bilddateien ist das Originalbild immer vorhanden. Der bisherige Text der Seite wird ersetzt (Strg+Z macht das rückgängig). Für die Neuerkennung wirkt die vorübergehende Umschaltung „Spalten erkennen“. Erkannt wird mit dem aktiven Profil; das Programm sagt „Neu erkennen mit“ und den Namen des Profils an. Wie beim Erfassen erscheint kein Fortschrittsdialog: Der aktuelle Schritt steht in der Statusleiste, der Arbeitston läuft (wenn das Profil ihn vorsieht), bei längeren Vorgängen kommt alle 15 Sekunden eine Ansage, und Esc bricht ab. Bei mehreren Seiten nennt die Ansage auch die Seite, zum Beispiel „Seite 40 von 76: Die KI schreibt Teil 2 von 5: 60 Prozent.“

**Abbrechen mit Esc:** Seiten, die schon fertig sind, behalten ihren neuen Text. Die angefangene Seite und alle weiteren behalten den bisherigen. totalScanX sagt zum Beispiel „Neu erkennen abgebrochen. 40 von 76 Seiten neu erkannt.“ Strg+Z nimmt auch das zurück.

Kann eine Seite nicht vollständig neu erkannt werden, behält sie ihren bisherigen Text, und die übrigen Seiten werden trotzdem neu erkannt. Am Ende nennt ein Meldungsfenster die betroffenen Seiten. Misslingen zwei Seiten nacheinander wegen eines Fehlers, hört totalScanX auf und behält, was bis dahin fertig ist.

Ein langes Dokument mit der KI neu zu erkennen dauert sehr lange: Rechnen Sie ohne schnelle Grafikkarte mit ein bis zwei Minuten je Seite. Bei PDF-Dateien mit Textebene ist das meist nicht nötig, denn der Text vom Öffnen ist schon der zuverlässigste.
## 5. Profile

Ein Profil ist eine Sammlung von Einstellungen zum **Erfassen** und **Verarbeiten**. Das aktive Profil wird in der Statusleiste genannt. Wechseln: Menü Erfassen > Profil. Verwalten: **Einstellungen > Profil-Einstellungen**.

### Standard-Profile

- **Erfassen und lesen**: Eine Seite erfassen, erkennen, ans Dokumentende anhängen, Cursor auf die neue Seite. Voreinstellung.
- **Erfassen mit KI**: Wie oben, aber die Erkennung übernimmt die lokale KI statt Tesseract. Damit lässt sich auch Handschrift lesen (siehe Abschnitt 4, Handschrift lesen).
- **Erfassen mit Windows-Texterkennung**: Wie „Erfassen und lesen“, aber die Erkennung übernimmt die in Windows eingebaute Texterkennung statt Tesseract (siehe Abschnitt 4, Windows-Texterkennung).
- **Nur Bild erfassen**: Scannt nur und speichert eine Bilddatei (TIFF, PNG, JPEG, BMP oder PDF), ohne Erkennung.
- **Postsortierungsvorschau**: Erfasst nur die oberen 30 Prozent, ohne Spaltenerkennung, ersetzt die aktuelle Seite. Gedacht für Briefumschläge.
- **Mehrseiten - Für jede Seite nachfragen**: Nach jeder Seite fragt ein Dialog: *Nächste Seite erfassen*, *Stapel umdrehen und Rückseiten erfassen* oder *Erfassung beenden*.
- **Mehrseiten - Automatisch**: Wartet zwischen den Seiten die eingestellte Zeit (0 bis 25 Sekunden) und erfasst von selbst weiter. Esc oder die Schaltfläche „Anhalten“ öffnet den Mehrseiten-Dialog.
- **Gedicht und Rezept**: Behält die Zeilenumbrüche des Originals bei.
- **Einzug - Stapel scannen**: Scannt alle Blätter, die im Einzug liegen, in einem Durchgang und fügt sie als Seiten an; der Cursor bleibt an der Lesestelle. Nur für Scanner mit Einzug.
- **Kopie drucken**: Arbeitet wie ein Kopierer: scannt eine Seite vom Vorlagenglas und druckt sie sofort, ohne Texterkennung und ohne Dialog. Das Programm sagt den Drucker an. Das Dokument bleibt unverändert. Eine leere Seite wird gemeldet und nicht gedruckt; so merken Sie, wenn das Blatt falsch herum liegt. Die Kopie hat Originalgröße; wie bei jedem Kopierer fehlt ein schmaler Rand. Nur wenn die Scanfläche deutlich größer als das Papier ist, wird verkleinert. Tipp: Legen Sie das Profil auf die Kopiertaste Ihres Scanners (Abschnitt 11). Gedruckt wird auf dem Standarddrucker von Windows. Ist dort ein PDF-Drucker eingestellt, nimmt totalScanX von selbst Ihren Papierdrucker; bei mehreren fragt es einmal und merkt sich die Wahl. Ist der Drucker ausgeschaltet, sagt das Programm es vor dem Scan.

Standard-Profile können geändert, aber nicht gelöscht oder umbenannt werden; geänderte erscheinen mit dem Zusatz „geändert“ und lassen sich über **Werkseinstellungen wiederherstellen** zurücksetzen.

### Profil-Einstellungen (Liste)

Die Liste zeigt alle Profile, das aktive mit „aktiv“. Schaltflächen: **Bearbeiten**, **Neu erstellen** (Kopie des gewählten Profils unter neuem Namen), **Als aktiv setzen**, **Umbenennen**, **Entfernen** (nur eigene, nicht aktive), **Werkseinstellungen wiederherstellen** (nur geänderte Standard-Profile).

### Registerkarte „Erfassen“ (Strg+Tab wechselt die Registerkarte)

- **Erfassungsmodus**: „Eine Seite“ oder „Mehrere Seiten nacheinander“. Bei mehreren Seiten: **Nach jeder Seite nachfragen** oder **Automatisch nach der Wartezeit** mit der **Wartezeit zwischen den Seiten** (0 bis 25 Sekunden). Diese beiden Felder sind gesperrt, solange „Eine Seite“ gewählt ist.
- **Farbmodus**: Farbe oder Graustufen.
- **Auflösung**: 200, 300, 400, 500 oder 600 dpi. 300 dpi reicht für normalen Druck; 400 dpi bei sehr kleiner Schrift, wenn der Scanner optisch so hoch auflöst.
- **Scanquelle**: **Vorlagenglas**, **Einzug: alle eingelegten Blätter** oder **Automatisch** (Einzug, wenn dort Papier liegt, sonst Vorlagenglas). Aus dem Einzug werden alle Blätter in einem Durchgang gescannt, jedes wird zu einer eigenen Seite. Leere Blätter werden übersprungen, die Ansage nennt ihre Zahl. Die Seitenlänge ist dabei A4. Esc bricht zwischen zwei Blättern ab. Hat der Scanner keinen Einzug oder liegt kein Papier darin, sagt eine Meldung das.
- **Beidseitig scannen**: Nur beim Einzug. Vorder- und Rückseite jedes Blatts werden nacheinander als Seiten eingefügt, leere Rückseiten übersprungen.
- **Ganze Auflagefläche scannen** oder **Nur den oberen Teil scannen** (nur Vorlagenglas) (10 bis 90 Prozent von oben; das Feld ist gesperrt, solange die ganze Auflagefläche gescannt wird).
- **Namen des Profils ansagen, wenn der Scan beginnt** (so hören Sie, mit welchem Profil erfasst wird), **Signalton beim Start und Arbeitston während der Erfassung**, **Signalton, wenn der Scan fertig ist**, **Erfassten Text von NVDA vorlesen lassen** (nach der Meldung liest NVDA den Text, und Cursor und Braillezeile gehen mit; braucht die direkten NVDA-Ansagen, für das Mitgehen NVDA 2024.1 oder neuer; bei „Erfassen und lesen“ standardmäßig an).
- **Neue Seite einfügen**: am Ende des Dokuments anhängen, nach der aktuellen Seite, vor der aktuellen Seite oder die aktuelle Seite ersetzen.

### Registerkarte „Verarbeitung“

- **Erkennung**: Texterkennung (Tesseract), Windows-Texterkennung, lokale KI, nur Bild oder „Keine, Kopie drucken“. Bei der Windows-Texterkennung sind „Unsicher erkannte Wörter durch ein Zeichen ersetzen“, die Einstellung für unsichere Seiten und die Spaltenerkennung gesperrt, weil sie nur mit Tesseract wirken.
- **Standard-Erkennungssprachen verwenden** oder eigene erste und zweite Sprache (Deutsch, Englisch, Französisch, Spanisch, Italienisch, Niederländisch, Türkisch, Russisch, Polnisch, Portugiesisch). Fehlende Sprachpakete werden vor dem Scan zum Download angeboten. Für Deutsch lädt das Programm das ausführlichere Sprachpaket (etwa 15 MB), das auch schlechte Vorlagen (niedrige Auflösung, stark komprimierte Bilder) genauer liest; ein älteres kleines Deutsch-Paket wird beim Start automatisch ersetzt.
- **Gescanntes Bild zur Seite speichern (Originalansicht)** (nötig für „Neu erkennen“ und die Originalansicht).
- **Ansagen, wie die Seite im Scanner lag** (in allen Profilen standardmäßig an; gedreht wird die Seite immer, die Einstellung bestimmt nur die Ansage), **Kleine Flecken entfernen (Entsprenkeln)** (für verschmutzte oder oft kopierte Vorlagen), **Leere Seiten verwerfen**.
- **Korrekturwörterbuch anwenden** (Wörterbuch aus Abschnitt 8).
- **Unsicher erkannte Wörter durch ein Zeichen ersetzen**: Wörter mit geringer Erkennungssicherheit werden durch das **Zeichen für unsichere Wörter** (Standard `*`) ersetzt. Das Feld für das Zeichen ist gesperrt, solange die Einstellung aus ist.
- **Wenn die Erkennung der ganzen Seite unsicher ist**: Das Programm kennt nach jeder Texterkennung deren Sicherheit. Liegt sie unter 60 Prozent, gilt die Seite als unsicher erkannt. Zur Wahl stehen: **Nachfragen, ob die lokale KI die Seite neu lesen soll** (Standard), **Seite automatisch mit der lokalen KI neu lesen**, **Nur warnen** und **Nichts tun**. Siehe „Qualitätsmeldung“ in Abschnitt 4.
- **Zeilenumbrüche beibehalten**: sonst werden Zeilen eines Absatzes zusammengezogen und Trennstriche aufgelöst.
- **Spaltenerkennung**: Spalten erkennen (Zeitungen) oder Spalten ignorieren (Rechnungen, Briefe über die ganze Breite).
- **Doppelseite in zwei Seiten teilen**.
- **Nach dem Erkennen**: zur neuen Seite springen oder an der aktuellen Lesestelle bleiben. Das zweite ist praktisch, wenn Sie beim Lesen zwischendurch eine Seite anhängen und Ihre Stelle behalten möchten.

### Registerkarte „Kopie“

Die Felder gelten nur, wenn bei „Erkennung“ der Eintrag „Keine, Kopie drucken“ gewählt ist; sonst sind sie gesperrt. Dafür sind dann Erfassungsmodus und Scanquelle gesperrt.

- **Anzahl der Kopien**: 1 bis 20.
- **Drucker**: **Automatisch** (Standarddrucker von Windows, aber kein PDF-Drucker) oder ein fester Drucker.
- **Kopie aufrecht drehen, wenn das Blatt verkehrt herum liegt**: Das Programm erkennt die Lage am Text. Das dauert etwas länger; ohne diese Einstellung wird schneller kopiert.

Ob in Farbe oder Graustufen kopiert wird, bestimmt der **Farbmodus** auf der Registerkarte „Erfassen“.

## 6. Mehrseitenerfassung

Bei den beiden Mehrseiten-Profilen (oder jedem Profil mit Erfassungsmodus „Mehrere“) erfasst das Programm Seite um Seite, bis Sie beenden.

**Stapel umdrehen und Rückseiten erfassen** hilft bei doppelseitigen Dokumenten: Erfassen Sie zuerst alle Vorderseiten (1, 3, 5), wählen Sie „Stapel umdrehen und Rückseiten erfassen“ und erfassen Sie dann die Rückseiten **in umgekehrter Reihenfolge** (6, 4, 2). Das Programm sortiert sie richtig ein. Erfassen Sie auch die Rückseite der letzten Seite, selbst wenn sie leer ist. Die Schaltfläche steht nicht zur Verfügung, wenn „Doppelseite in zwei Seiten teilen“ aktiv ist.

Endet die Erfassung mit einem Scannerfehler (zum Beispiel weil kein Papier mehr eingelegt ist), bleiben die bereits erfassten Seiten erhalten.

## 7. Dokumente und Dateien

Mehrere Dokumente können gleichzeitig geöffnet sein; **Strg+F6** schaltet zum nächsten um und nennt dessen Namen. Neue Dokumente heißen Namenlos, Namenlos2, …

- Strg+N, Neu
- Strg+O, Öffnen
- Menü Datei, Datei anhängen (Seiten werden ans Dokumentende gesetzt)
- Strg+F4, Schließen
- Strg+S, Speichern. totalScanX sagt danach „Gespeichert:“ und den Dateinamen an (Sprache und Braillezeile, mit den direkten NVDA-Ansagen).
- Menü Datei, Speichern unter
- Strg+Umschalt+S, Seiten speichern (aktuelle Seite oder Bereich wie `2-6` oder `2,3,4`)
- Strg+P, Drucken (Text oder gescanntes Bild, siehe „Drucken“ weiter unten)
- Menü Datei, Dokumenteigenschaften
- Menü Datei, Zuletzt geöffnet (die letzten fünf .tsx-Dateien)

**Drucken**

Strg+P öffnet den Dialog „Drucken“ mit drei Feldern:

- **Was drucken**: Text oder Bild (das gescannte Original). Vorgewählt ist, was Sie gerade ansehen: in der Textansicht der Text, in der Originalansicht das Bild.
- **Umfang**: ganzes Dokument oder aktuelle Seite.
- **Schriftgröße (nur Text)**: 12 bis 36 Punkt. Ab 18 Punkt ist es Großdruck mit schmaleren Rändern; Wörter, die nicht in eine Zeile passen, werden getrennt. Das Programm merkt sich die Größe.

Nach „Weiter“ folgt der Windows-Druckdialog mit der Wahl des Druckers. Bilder werden in Originalgröße gedruckt, jedes auf ein eigenes Blatt; was nicht aufs Blatt passt, wird verkleinert. Ist die Originalgröße nicht bekannt, etwa bei Fotos oder älteren tsx-Dateien, füllt das Bild das Blatt. Haben einzelne Seiten kein Bild, nennt das Programm sie vorher.

Wie Sie ein Blatt direkt kopieren, steht in Abschnitt 5 unter „Kopie drucken“.

**Dateiformate**

- **.tsx**: das eigene Format. Es enthält alle Seiten mit Text, Seitenzahlen, Lesezeichen und Originalbildern. Standardformat zum Speichern.
- **Export** (Datei > Speichern unter oder Seiten speichern, Auswahlliste „Dateityp“):
  - **Word-Dokument (.docx)**: der Text aller Seiten zum Weitergeben und Weiterbearbeiten. Jede Seite beginnt auf einer neuen Seite, Absätze bleiben erhalten, die Schrift ist Arial 12 Punkt, als Sprache ist Deutsch eingetragen. Bilder und Lesezeichen sind nicht enthalten.
  - **Durchsuchbares PDF (.pdf)**: Jede Seite zeigt das Originalbild, wie es gescannt wurde; darunter liegt unsichtbar der erkannte Text an der richtigen Stelle. Empfänger sehen das Schreiben im Original und können darin suchen, Text markieren und kopieren; ein Screenreader liest den Text vor. Die Textschicht erzeugt Tesseract OCR beim Speichern neu aus dem Originalbild (etwa zwei Sekunden je Seite). **Wichtig:** Ihre Korrekturen am Text und der Text aus „Erfassen mit KI“ stehen deshalb nicht in diesem PDF; wenn es auf den korrigierten Text ankommt, geben Sie das Word-Dokument weiter. Seiten ohne Originalbild werden als reine Textseiten mit Ihrem Text gesetzt. Esc bricht das Erstellen ab.
  - **Textdatei (.txt), RTF-Datei (.rtf), HTML-Datei (.html)**: nur der Text, ohne Bilder und Lesezeichen.
  - **PDF nur mit Originalbildern, ohne Text (.pdf)**: nur die Bilder der Seiten; nicht durchsuchbar und für Screenreader nicht lesbar. Nur möglich, wenn Originalbilder vorhanden sind.
- **Öffnen**: .tsx, .txt, .rtf, .pdf und Bilddateien (.png, .jpg, .bmp, .tif, .gif, .pcx). Bei PDFs mit Textebene übernimmt totalScanX den genauen Text der Datei, siehe „PDF-Dateien mit Textebene“ weiter unten. Von jeder PDF-Seite wird auch das Seitenbild gespeichert (Originalansicht). Erkannt werden reine Bild-PDFs und Bilder beim Öffnen (mit festen Einstellungen und den Standard-Erkennungssprachen, unabhängig vom aktiven Profil; ob mit Tesseract oder der Windows-Texterkennung, legen Sie unter Einstellungen > Allgemeine Einstellungen fest).
- **Aus dem Explorer öffnen**: Ist totalScanX für tsx-Dateien eingetragen (Einstellungen > Allgemeine Einstellungen > Registerkarte Allgemein, „tsx-Dateien mit totalScanX öffnen“), öffnet Eingabe oder Doppelklick auf eine tsx-Datei im Explorer sie in totalScanX. Läuft totalScanX schon, öffnet das laufende Programm die Datei und kommt nach vorn.

**PDF-Dateien mit Textebene**

- **Vollständig:** totalScanX zählt nach, dass jedes Zeichen der Textebene im Dokument ankommt. Zeichen, die in der PDF-Datei keinen Text haben und deshalb von Screenreadern übergangen werden, liest es aus dem Seitenbild. Bleibt etwas unlesbar, steht dort `[?]`, und eine Meldung nennt die Seite.
- **Text in Bildern:** Steht Text nur als Bild auf der Seite, zum Beispiel in einem Logo, erkennt totalScanX ihn und setzt ihn ans Ende der Seite unter „Text in Bildern“. Tabellen mit Linien werden Zelle für Zelle gelesen, zum Beispiel „A: Mit Farbstoff; 1: Glutenhaltiges Getreide“. Dieser Teil kann Lesefehler enthalten, vor allem bei Zierschrift.
- **Speisekarten, Preislisten und Tabellen** werden Spalte für Spalte gelesen. Name und Preis stehen in derselben Zeile, hochgestellte Kennzeichen für Zusatzstoffe und Allergene in Klammern hinter dem Namen, zum Beispiel „ULTIMATE NACHOS (1,A1,G,I) 10,2“. Mehrere Preise sind durch Strichpunkt getrennt, Mengen mit Preis stehen zusammen: „0,3 l: 4,6; 0,5 l: 6,2“.
- Steht der Preis in der PDF-Datei mittig unter dem Gericht, setzt totalScanX ihn hinter den Namen; die Beschreibung folgt in der nächsten Zeile.
- Andere Seiten behalten die Reihenfolge, die in der PDF-Datei festgelegt ist.
- Das Öffnen dauert dadurch einige Sekunden je Seite. Mit Esc brechen Sie ab.

**Speisekarten als Bild oder Scan, Preislisten in Bild-PDF-Dateien**

- Findet die Texterkennung mit Tesseract mehrere Preise auf der Seite und handelt es sich um eine Speisekarte oder um die Seite einer PDF-Datei, sucht totalScanX das Bild noch einmal gründlich ab und setzt Nummer, Name, Kennzeichen und Preis in eine Zeile, zum Beispiel „28A. PIDE MIT SUCUK (1,2,4,A,G,C) 8.20 €“. Das dauert etwa 10 bis 20 Sekunden je Seite. Im Profil muss die Spaltenerkennung eingeschaltet sein. Andere gescannte Seiten mit Beträgen, zum Beispiel Rechnungen, Briefe oder Prospekte, bleiben so, wie sie erkannt wurden.
- Ein Fragezeichen in der Klammer, zum Beispiel „(L?)“, bedeutet: Dieses Kennzeichen ist nicht sicher gelesen.
- Zierschrift, die sich nicht lesen lässt, erscheint als „[nicht lesbar]“. Abweichungen zwischen den Durchgängen stehen am Ende der Seite unter „Bitte prüfen“.
- Bei Bildern sind Lesefehler nie ganz auszuschließen. Fragen Sie bei Allergien bitte immer im Restaurant nach.

Beim Schließen eines Dokuments oder Beenden des Programms fragt totalScanX bei ungespeicherten Änderungen: **Speichern**, **Nicht speichern** oder **Abbrechen**. Das gilt auch vor einem Update. Nach **Speichern** meldet totalScanX „Gespeichert und geschlossen:“ beziehungsweise beim Beenden „Gespeichert: … totalScanX wird beendet.“ Beim Beenden bleibt das Fenster dafür etwa zwei Sekunden stehen.

totalScanX merkt sich den Ordner, den Sie zuletzt beim Öffnen oder Speichern gewählt haben, auch nach einem Neustart. Der nächste Dateidialog beginnt dort. „Speichern unter“ beginnt bei einem schon gespeicherten Dokument in dessen eigenem Ordner. Beim ersten Mal, oder wenn der gemerkte Ordner gerade nicht erreichbar ist (zum Beispiel ein abgezogener USB-Stick), gilt der Standardordner: Einstellungen > Allgemeine Einstellungen > Ordner für Ihre Dokumente (Voreinstellung: Dokumente\totalScanX). Wenn Sie diesen Standardordner ändern, beginnen die Dateidialoge wieder dort. Die Suche in allen Dokumenten (F7) durchsucht immer den Standardordner.

### Vorschlag für den Dateinamen

Beim ersten Speichern eines neuen Dokuments schlägt das Programm einen Namen aus Datum, Absender und Art des Schreibens vor, zum Beispiel „2026-11-03 Stadtwerke Musterstadt GmbH Rechnung“. Das Datum steht vorn und in der Reihenfolge Jahr-Monat-Tag, damit die Dateien im Ordner nach Datum sortiert sind. Den Vorschlag gibt es nur, wenn im Text ein Datum oder eine Art (Rechnung, Mahnung, Bescheid …) gefunden wurde; sonst bleibt es beim bisherigen Namen. Sie können den Vorschlag im Feld „Dateiname“ jederzeit überschreiben. Haben Sie vorher „Brief auf einen Blick“ (F3) benutzt, werden dessen Angaben verwendet.

### In allen Dokumenten suchen (F7)

**Datei > In allen Dokumenten suchen** durchsucht alle gespeicherten Dokumente im Ordner für Ihre Dokumente samt Unterordnern, und zwar totalScanX-Dokumente (.tsx) und Textdateien (.txt). So finden Sie ein Schreiben wieder, ohne Papier oder Dateien einzeln durchzugehen.

1. Geben Sie unter **Suchen nach** ein oder mehrere Wörter ein und drücken Sie die Eingabetaste. Mehrere Wörter müssen alle auf derselben Seite stehen; Groß- und Kleinschreibung spielt keine Rolle.
2. Die Liste **Treffer** nennt je Treffer den Dateinamen, die Seite und die Textstelle. Neuere Dateien stehen oben. Das Programm zeigt höchstens 300 Treffer.
3. **Öffnen** (oder Eingabetaste in der Liste) öffnet das Dokument auf der Seite des Treffers und markiert das gefundene Wort.

### Als Hörfassung speichern (F8)

**Datei > Als Hörfassung speichern** spricht das Dokument mit einer Stimme von Windows und speichert es als Tondatei, die Sie auf dem Telefon oder einem Abspielgerät hören können.

- **Umfang**: ganzes Dokument oder aktuelle Seite.
- **Stimme**: alle in Windows installierten Stimmen; deutsche Stimmen stehen oben. Weitere Stimmen lassen sich in den Windows-Einstellungen unter Zeit und Sprache > Sprachausgabe hinzufügen. Eine Stimme kann zweimal erscheinen (klassisch mit dem Zusatz „Desktop“ und in der neueren Fassung). Die natürlichen Stimmen der Windows-Sprachausgabe stehen anderen Programmen nicht zur Verfügung und fehlen deshalb in der Liste.
- **Sprechtempo**: Langsam, Normal, Etwas schneller oder Schnell.
- **Vor jeder Seite die Seitenzahl ansagen**: hilft, sich in langen Dokumenten zurechtzufinden.

Danach wählen Sie Ordner, Namen und Format: **MP3** (klein, etwa 0,5 MB je Minute) oder **WAV** (unkomprimiert, etwa 5 MB je Minute). Es entsteht eine Datei für den gewählten Umfang. Stimme und Tempo merkt sich das Programm. Für MP3 wird der in Windows eingebaute Kodierer benutzt; es wird nichts zusätzlich installiert. Abbrechen im Fortschrittsdialog verwirft die unfertige Datei.

## 8. Bearbeiten

Die Bearbeitungsfunktionen brauchen den Bearbeitungsmodus (Strg+E), außer Kopieren, Markieren und Suchen.

- Strg+Z, Rückgängig (die letzte Seiten-Aktion oder Texteingabe)
- Strg+X, Ausschneiden
- Strg+C, Kopieren
- Strg+V, Einfügen
- Strg+A, Alles auf der aktuellen Seite markieren
- Strg+F, Text suchen (über alle Seiten)
- Strg+Umschalt+F, Weitersuchen
- Strg+H, Text ersetzen (einzeln oder „Alles ersetzen“)
- Strg+Eingabe, Seitenumbruch einfügen (teilt die Seite an der Cursorposition)
- Strg+Umschalt+Entf, Seitenumbruch löschen (verbindet die aktuelle mit der nächsten Seite)
- Strg+Entf, Aktuelle Seite löschen (mit Rückfrage)
- Menü Bearbeiten, Seite verschieben (nach oben/unten, Anfang, Ende, Zielseite oder relativ wie `+2`)
- Menü Bearbeiten, Seiten neu nummerieren
- Strg+Umschalt+Leertaste, Leerzeilen entfernen (im ganzen Dokument, auf Wunsch auch Kopf- und Fußzeilen)
- Strg+Leertaste, Doppelte Leerzeichen entfernen (im ganzen Dokument)
- Menü Bearbeiten, Wörter zählen
- Menü Bearbeiten, Korrekturwörterbuch
- F2, Mit KI bearbeiten

**Seiten neu nummerieren**: Die aktuelle Seite bekommt die eingegebene Zahl, alle folgenden werden fortlaufend weitergezählt. Die Zahl muss größer sein als die der vorherigen Seite. Mit dem Kontrollfeld „Auf Originalnummerierung zurücksetzen“ kehren Sie zur laufenden Nummerierung zurück. In „Gehe zu“ gilt die angezeigte Seitenzahl.

**Leerzeilen entfernen** (Strg+Umschalt+Leertaste): Öffnet einen Dialog mit fünf Kontrollfeldern. Die Auswahl gilt für alle Seiten des Dokuments. Die ersten drei Felder sind schon eingeschaltet, meist genügt also die Eingabetaste:

- Alle Leerzeilen am Seitenanfang entfernen
- Alle Leerzeilen am Seitenende entfernen
- Mehrere Leerzeilen in der Mitte auf eine verkürzen: Einzelne Leerzeilen zwischen Absätzen bleiben erhalten.
- Kopfzeile löschen: löscht auf jeder Seite die erste Zeile mit Text. Dieses Feld ist ausgeschaltet, weil dabei Text verloren geht.
- Fußzeile löschen: löscht auf jeder Seite die letzte Zeile mit Text, zum Beispiel die Seitenzahl. Auch dieses Feld ist ausgeschaltet.

Zeilen, die nur Leerzeichen oder Tabulatoren enthalten, zählen als leer. Seiten mit nur einer Textzeile behalten diese immer. Danach nennt eine Meldung, wie viele Zeilen auf wie vielen Seiten entfernt wurden. Strg+Z macht das Entfernen rückgängig. Das Originalbild bleibt unverändert.

**Doppelte Leerzeichen entfernen** (Strg+Leertaste): Ersetzt im ganzen Dokument mehrere Leerzeichen hintereinander durch ein einziges, auch am Zeilenanfang. Zeilenumbrüche und Tabulatoren bleiben. Danach nennt eine Meldung, wie viele Stellen auf wie vielen Seiten ersetzt wurden, oder dass nichts zu ersetzen war. Strg+Z macht das Ersetzen rückgängig.

**Korrekturwörterbuch**: Ein Wörterbuch aus „falsch erkanntes Wort“ und „Korrektur“ (ganze Wörter, ohne Leerzeichen im falschen Wort; die Korrektur darf Leerzeichen enthalten), optional mit Beachtung der Groß-/Kleinschreibung. Es wird bei jedem Scan automatisch angewendet (Profil-Einstellung) und kann mit „Auf Dokument anwenden“ nachträglich auf das ganze Dokument angewendet werden.

Das Korrekturwörterbuch steht in einer eigenen Datei: `%APPDATA%\totalScanX\corrections.json` (im Explorer in die Adresszeile oder mit Windows+R den Ordner `%APPDATA%\totalScanX` eingeben). So können Sie es an andere weitergeben:

- Weitergeben: die Datei corrections.json kopieren, zum Beispiel per E-Mail oder auf einen USB-Stick.
- Übernehmen: totalScanX beenden, die erhaltene Datei in den Ordner `%APPDATA%\totalScanX` legen und die vorhandene ersetzen, dann totalScanX starten. Das eigene Wörterbuch wird dabei ersetzt, nicht ergänzt; wer es behalten möchte, sichert die alte Datei vorher.
- In der Datei stehen die Einträge mit englischen Feldnamen: „wrong“ (falsch erkanntes Wort), „right“ (Korrektur) und „match_case“ (Groß-/Kleinschreibung beachten). So bleibt sie in jeder Sprachfassung von totalScanX gleich.
- Ist die Datei beschädigt, lässt totalScanX sie unverändert und arbeitet ohne Wörterbuch weiter, bis sie wieder lesbar ist oder gelöscht wird.

**Brief auf einen Blick** (F3): Nennt die fünf wichtigsten Angaben eines Schreibens: **Absender, Datum, Art** (Rechnung, Mahnung, Bescheid, Werbung …), **Betrag** und **Frist**. Das Ergebnis erscheint in einem Fenster, zuerst als ein Satz („Rechnung von Stadtwerke Musterstadt GmbH vom 3.11.2026. Betrag 96,40 Euro. Frist 24.11.2026.“), darunter als Liste. Mit **Als neue Seite einfügen** oder **Kopieren** lässt es sich weiterverwenden. Ausgewertet wird das ganze Dokument.

Ist die lokale KI eingerichtet, liest sie das Schreiben (einige Sekunden). Zum Schutz vor erfundenen Angaben übernimmt das Programm Datum, Betrag, Frist und Absender der KI nur, wenn sie sich im Text wiederfinden; sonst steht dort „keine Angabe“. Ohne lokale KI arbeitet eine einfache Auswertung nach festen Mustern; sie findet weniger, ist aber sofort fertig. Bitte prüfen Sie wichtige Angaben wie Beträge und Fristen immer im Originaltext.

**Mit KI bearbeiten** (F2): Die lokale KI bearbeitet den bereits erkannten Text. Es wird nichts ins Internet gesendet. Voraussetzung ist die eingerichtete lokale KI (Einstellungen > Lokale KI installieren), wie bei dem Profil „Erfassen mit KI“.

1. Wählen Sie den **Umfang**: aktuelle Seite oder ganzes Dokument.
2. Wählen Sie die **Aufgabe**: kurz oder ausführlich zusammenfassen, Stichpunkte, in leichter Sprache erklären, wichtige Angaben herausziehen (Datum, Beträge, Fristen, Kontodaten, Telefonnummern …), eine Frage zum Text beantworten, ins Englische oder Deutsche übersetzen, Erkennungsfehler korrigieren oder eine eigene Anweisung ausführen. Bei „Frage“ und „Eigene Anweisung“ geben Sie im Feld darunter die Frage oder Anweisung ein. Als letzte Aufgabe steht Ihre **gespeicherte eigene Anweisung** zur Wahl (Standardname „Gespeicherte eigene Anweisung“); Name und Text legen Sie unter Einstellungen > Allgemeine Einstellungen auf der Registerkarte „KI-Anweisungen“ fest. Auch den Wortlaut aller anderen Aufgaben können Sie dort ändern.
3. Mit „Starten“ beginnt die KI. Ein Fortschrittsdialog zeigt Prozent und Restzeit; „Abbrechen“ beendet die Aufgabe.
4. Das Ergebnis erscheint in einem eigenen Fenster als Webseite: Überschriften, Aufzählungen, Tabellen und Hervorhebungen, die die KI setzt, werden als solche angezeigt, und Sie lesen sie mit dem Lesemodus des Screenreaders wie eine Internetseite (bei NVDA zum Beispiel mit H zur nächsten Überschrift und L zur nächsten Liste). Mit Tab erreichen Sie die Schaltflächen: „Als neue Seite einfügen“ übernimmt das Ergebnis hinter der aktuellen Seite in das Dokument, „Kopieren“ legt es in die Zwischenablage. In beiden Fällen wird reiner Text ohne Auszeichnungszeichen übernommen; Aufzählungen beginnen mit einem Spiegelstrich. Übersetzungen und korrigierter Text werden unverändert angezeigt und übernommen. Ihr Originaltext wird nie verändert.

Dauer auf einem Rechner ohne starke Grafikkarte: kurze Fragen etwa 5 Sekunden, eine Zusammenfassung einer Seite etwa 10 Sekunden, die Übersetzung einer halben Seite etwa 25 Sekunden. **Mehrere Seiten auf einmal:** Beim Zusammenfassen, bei Stichpunkten, Fragen und beim Herausziehen von Angaben liest die KI bis etwa 5000 Wörter (rund zehn Seiten) am Stück; gemessen wurde für 4300 Wörter etwa eine Minute. Noch längere Texte werden in Teilen gelesen und dauern länger (6700 Wörter: gut zwei Minuten). Beim Übersetzen und beim Korrigieren von Erkennungsfehlern ist die Antwort so lang wie der Text; dort wird ab etwa 2200 Wörtern in Teilen gearbeitet, und das Ergebnis wird zusammengesetzt. Der Fortschrittsdialog zeigt den Gesamtfortschritt und die geschätzte Restzeit für die ganze Aufgabe. Auszeichnungen der KI (zum Beispiel Sternchen für Fettschrift und Aufzählungen) erscheinen nicht als Zeichen, sondern als Formatierung der Webseite; der Screenreader liest daher keine Sternchen vor.

**Wichtig:** Die KI kann sich bei Zahlen, Namen und Daten irren oder etwas falsch zusammenfassen. Prüfen Sie wichtige Angaben, zum Beispiel Beträge und Fristen, immer im Originaltext. Das Ergebnisfenster weist darauf hin.

## 9. Navigation und Lesezeichen

Zum Blättern gibt es im Menü Navigation das Untermenü „Seite wechseln“ mit den Einträgen Erste Seite, Letzte Seite, Vor (nächste Seite) und Zurück (vorherige Seite). Schneller geht es mit den Tasten:

- Strg+Bild ab, nächste Seite
- Strg+Bild auf, vorherige Seite
- Strg+Umschalt+Bild ab, letzte Seite
- Strg+Umschalt+Bild auf, erste Seite
- Strg+G, Gehe zu (Seite oder Lesezeichen)
- F9, Lesezeichen verwalten (hinzufügen, umbenennen, löschen, hingehen; sortiert nach Name oder Ort)
- Strg+F9, Lesezeichen an der Cursorposition einfügen

Lesezeichen merken sich Seite und Textposition. Wird der Text davor stark geändert, kann die Position leicht abweichen.

## 10. Ansicht

- Strg+Umschalt+V, Zwischen Text- und Originalansicht wechseln
- Strg+Umschalt+R, Bild nach rechts drehen
- Strg+Umschalt+Q, Bild nach links drehen (auch Strg+Umschalt+L, falls nicht von einem anderen Programm belegt)
- Strg+Plus, Zoom größer (Haupttastatur, auch mit Umschalt, und Ziffernblock)
- Strg+Minus, Zoom kleiner
- Strg+Umschalt+W, Auf Seitenbreite zoomen

Die Originalansicht gibt es nur für Seiten mit Originalbild. In der Originalansicht scrollen Sie mit den Pfeiltasten und Bild auf/ab.

## 11. Schnellfunktionen und Scannertasten

Die früheren Schnelltasten F5 bis F8 gibt es nicht mehr; alles läuft einheitlich über die **Profile** (Erfassen > Profil wählen, F4 erfasst mit dem aktiven Profil).

Scannertasten: Bei WIA-Scannern liest das Programm aus dem Treiber, welche Tasten der Scanner hat (zum Beispiel Scannen, Kopieren/Drucken, E-Mail, Fax, OCR). Jeder Taste lässt sich ein **Profil** zuordnen; ein Tastendruck am Scanner erfasst dann direkt mit diesem Profil und seinen Einstellungen. Zur Auswahl stehen dieselben Profile wie im Menü Erfassen > Profil, dazu „(keine Belegung)“. Beim Programmstart fragt totalScanX einmalig pro Scanner, ob die Tasten belegt werden sollen. Später ändern Sie die Belegung unter **Einstellungen > Allgemeine Einstellungen** auf der Registerkarte **Scannertasten**. Welche physische Taste gedrückt wurde, kann Windows nicht unterscheiden, nur ihre Art. Bei TWAIN-Scannern gibt es keine Tastenüberwachung. Die früheren festen Tastenbelegungen aus dem Assistenten sind entfallen.

**Bei Windows eintragen:** Manche Scanner schicken einen Tastendruck nur an das Programm, das Windows für diese Taste als Standard kennt. Damit die Tasten bei jedem Scanner sicher ankommen, trägt sich totalScanX auf Wunsch bei Windows als Standardprogramm für die Tasten Ihres Scanners ein:

- Nach dem Belegen der Tasten beim Programmstart fragt totalScanX, ob es sich eintragen soll. Später geht das auf der Registerkarte **Scannertasten** mit der Schaltfläche **Bei Windows eintragen**; **Bei Windows austragen** macht es rückgängig. Über den Schaltflächen steht, ob totalScanX gerade eingetragen ist. Bedienbar ist nur die Schaltfläche, die gerade passt; die andere ist ausgegraut und wird beim Wechsel mit Tab übersprungen. Wurde die Programmdatei seit dem Eintragen verschoben, sind beide bedienbar: dann bitte erneut eintragen.
- Dafür fragt Windows einmal nach Ihrer Zustimmung (Sicherheitsabfrage „Möchten Sie zulassen, dass durch diese App Änderungen an Ihrem Gerät vorgenommen werden?“). Ohne diese Zustimmung lässt Windows den Eintrag nicht zu.
- Danach startet Windows totalScanX beim Tastendruck, falls es noch nicht läuft, und das Programm erfasst mit dem Profil der Taste. Läuft totalScanX schon, übernimmt das laufende Programm den Tastendruck. Kommt ein Tastendruck auf beiden Wegen an, wird er nur einmal ausgeführt.
- Ist eine Taste nicht belegt, sagt totalScanX „Scannertaste … ist nicht belegt.“
- Manche Treiber nennen ihre Tasten nicht direkt, haben sie aber bei Windows hinterlegt. totalScanX liest sie dann von dort und trägt sich, falls nötig, auf einem älteren Windows-Weg ein, den auch andere Scanprogramme benutzen. Dabei startet es den Windows-Dienst für Scanner und Kameras kurz neu. Die vorige Einstellung wird gesichert und beim Austragen wiederhergestellt.
- Ein anderes Programm, das bisher auf die Tasten reagiert hat, tut das nach dem Eintragen nicht mehr.
- Wenn Sie die Programmdatei totalScanX.exe an einen anderen Ort verschieben, tragen Sie totalScanX bitte erneut ein; Windows startet sonst die alte Stelle.

## 12. Einstellungen

- **Allgemeine Einstellungen** (vier Registerkarten, Strg+Tab wechselt):
  - **Allgemein**: Ordner für Ihre Dokumente, Start im Bearbeitungsmodus, automatische Updates, Protokolldatei, Ansagen über NVDA, erste und zweite Erkennungssprache, Texterkennung beim Öffnen von Bildern und PDF-Dateien (Tesseract oder Windows-Texterkennung), Eintrag im Startmenü und Verknüpfung auf dem Desktop für totalScanX, Tastenkürzel zum Starten (Strg+Alt und ein Buchstabe oder keines). Das Tastenkürzel gehört zum Eintrag im Startmenü; gibt es keinen, zur Verknüpfung auf dem Desktop. Die Buchstaben E, M, N und Q stehen nicht zur Wahl: Strg+Alt mit E, M oder Q schreibt auf deutschen Tastaturen €, µ und @, und Strg+Alt+N startet NVDA. Wirkt das Tastenkürzel nicht sofort, hilft einmal Abmelden und wieder Anmelden.
  - **KI-Anweisungen**: die Anweisungen, die „Mit KI bearbeiten“ (F2) an die lokale KI gibt. Wählen Sie unter **Aufgabe** einen Eintrag und ändern Sie die **Anweisung an die KI**; mit **Auf Standard zurücksetzen** kehrt der Eintrag zum ursprünglichen Wortlaut zurück. Bei „Frage zum Text beantworten“ und „Eigene Anweisung“ steht `%s` für die Eingabe, die Sie im F2-Dialog machen; fehlt `%s`, wird die Eingabe hinten angehängt. Der letzte Eintrag ist eine **gespeicherte eigene Anweisung**: Sie geben ihr einen Namen (erscheint in der Aufgabenliste von F2) und schreiben die Anweisung selbst. Sie wirkt auf den gewählten Text (Seite oder Dokument). Ist sein Text leer, weist F2 darauf hin. Geändert wird erst nach OK.
  - **Scannertasten**: Für jede Taste, die Ihr Scanner meldet, wählen Sie ein Profil oder „(keine Belegung)“ (siehe Abschnitt 11). Meldet der Treiber keine Tasten, werden die üblichen Tastenereignisse trotzdem überwacht. Bei TWAIN-Scannern gibt es keine Tasten.
  - **Töne**: Hier stellen Sie ein, wie die Töne der Erfassung klingen: der **Startton** (die Erfassung beginnt), der **Arbeitston** (wiederholt sich während der Erfassung) und der **Fertigton** (der Scan ist fertig). Für jeden Ton gibt es die Tonhöhe in Hertz (100 bis 4000, höhere Zahl = höherer Ton), die Länge in Millisekunden (20 bis 1000) und eine Schaltfläche zum Anhören. Beim Arbeitston stellen Sie zusätzlich den **Abstand in Sekunden** ein (1 bis 30, Standard 3). „Alle Töne auf Standard zurücksetzen“ stellt die ursprünglichen Werte wieder her (Startton 600 Hertz, Arbeitston 450 Hertz, Fertigton 900 Hertz, je 70 Millisekunden, Abstand 3 Sekunden). Ob ein Ton überhaupt gespielt wird, bestimmt weiterhin das Profil.
- **Profil-Einstellungen**: siehe Abschnitt 5.
- **Geräteauswahl**: Scanner (und Schnittstelle) wählen. Der Scanner wird gemerkt. Die Geräteauswahl sucht jedes Mal neu; ist kein Scanner bereit, erscheint die Meldung „Kein Scanner gefunden“ mit „Erneut suchen“ und „Abbrechen“.
- **Lokale KI installieren**: Lädt die lokale KI (etwa 8 GB), falls sie noch nicht oder nicht vollständig eingerichtet ist, und prüft vorher den freien Platz. Fehlt nur eines der beiden Modelle, wird nur dieses nachgeladen (dann genügen 5 GB). Ist sie schon vorhanden, meldet das Programm das nur. Tesseract OCR wird beim Programmstart eingerichtet.
- **Beim Start nach Updates suchen** (Allgemeine Einstellungen, Registerkarte Allgemein): ein- oder ausschalten.
- **Protokolldatei totalScanX.log schreiben**: Standard ist aus. Eingeschaltet schreibt das Programm Start, Scans, Dateivorgänge und Fehler in die Protokolldatei (siehe Abschnitt 14). Gilt sofort.
- **tsx-Dateien mit totalScanX öffnen (Eingabe oder Doppelklick im Explorer)**: Trägt totalScanX bei Windows als Programm für tsx-Dateien ein, nur für Ihr Benutzerkonto und ohne Sicherheitsabfrage. Ausschalten entfernt den Eintrag wieder. Haben Sie in Windows selbst schon ein anderes Programm für tsx-Dateien gewählt, hat diese Wahl Vorrang; totalScanX sagt dann, wie Sie das ändern: im Explorer auf einer tsx-Datei die Anwendungstaste, „Öffnen mit“ > „Andere App auswählen“, totalScanX wählen und „Immer“. Wenn Sie die Programmdatei an einen anderen Ort verschieben, schalten Sie die Einstellung bitte aus und wieder ein.
- **Wichtige Meldungen direkt über NVDA sprechen**: Mit dem Screenreader NVDA sagt totalScanX dann Meldungen sofort an und zeigt sie auf der Braillezeile, zum Beispiel „Seite 3 von 12“ beim Blättern mit Strg+Bild auf/ab, „Gespeichert“ nach Strg+S, „Bearbeitungsmodus“ / „Nur-Lese-Modus“ bei Strg+E, „Originalansicht“ / „Textansicht“, „Bild nach rechts gedreht“, „Zoom 125 Prozent“ (auch „Größter Zoom erreicht“), „Auf Seitenbreite gezoomt, Zoom 76 Prozent“ sowie Meldungen wie „Seite gelöscht“. Dafür braucht das Programm den **NVDA Controller Client** von NV Access (kleine Datei, etwa 4,5 MB Download, Lizenz LGPL 2.1). Er wird nur nach Ihrer Zustimmung aus dem Internet geladen und neben dem Programm im Ordner „nvda“ gespeichert. Beim Programmstart fragt totalScanX einmal danach, wenn NVDA läuft. Antworten Sie mit „Nein“, wird das gemerkt und nicht erneut gefragt; Sie können es hier jederzeit nachholen (Kontrollfeld einschalten, die Datei wird dann geladen). Ausschalten stellt die Ansagen wieder ab. Läuft NVDA nicht, geschieht nichts. **Angesagt wird nur, solange totalScanX im Vordergrund ist:** Wechseln Sie während einer langen Aufgabe mit Alt+Tab in ein anderes Programm, bleibt totalScanX dort still, in Sprache und Braille, auch wenn die Aufgabe fertig ist. Der erfasste Text wird dann auch nicht vorgelesen. Zurück in totalScanX steht der Stand in der Statusleiste. Die Statuszeile wird weiterhin gefüllt.

Alle Einstellungen werden in `%APPDATA%\totalScanX\settings.json` gespeichert, das Korrekturwörterbuch daneben in `corrections.json` (Abschnitt 8).

### Lokale KI

Für „Erfassen mit KI“ lädt das Programm auf Wunsch eine lokale KI-Software in den Unterordner `ollama` des Programmordners und zwei Modelle: **glm-ocr** (rund 2 GB) liest die gescannte Seite, **gemma4:e2b** (rund 4,5 GB) bearbeitet Text für „Mit KI bearbeiten“ (F2) und „Brief auf einen Blick“ (F3). Insgesamt werden dafür etwa 8 GB Speicherplatz benötigt. Das Programm prüft zuerst, ob am Zielort mindestens 8 GB frei sind; ist das nicht der Fall, meldet es den tatsächlich freien Platz und lädt nichts. Erst danach kommt die Rückfrage, die den Bedarf und den freien Platz nennt. Wer die KI schon hatte, wird beim Start einmal gefragt, ob das fehlende Modell nachgeladen werden soll (dafür genügen 5 GB). Ein früher geladenes Textmodell bleibt dabei im Ordner `ollama` liegen; das Programm benutzt es nicht mehr. Die KI liest das Bild und gibt den Text aus. Während der Verarbeitung zeigt ein Dialog Prozent und geschätzte Restzeit; das erste Mal dauert länger, weil das Modell geladen wird.

## 13. Handbuch, Über und Updates

- **Handbuch** (F1): zeigt dieses Handbuch als Webseite im Programmfenster. Das Handbuch ist in der Programmdatei enthalten; eine zusätzliche Datei ist nicht nötig. Mit Strg+Bild auf/ab, Pfeiltasten oder dem Lesemodus des Screenreaders navigieren Sie durch die Überschriften und Listen; Esc schließt.
- **Handbuch als Datei speichern** (Strg+F1): speichert dieses Handbuch als Webseite „totalScanX Handbuch.html“, damit Sie es auch ohne totalScanX lesen, im Browser durchsuchen, drucken oder weitergeben können. Die Datei kommt in den Ordner, in dem auch totalScanX liegt. Darf totalScanX dort nicht schreiben (zum Beispiel unter C:\Programme), kommt sie in den Ordner für Ihre Dokumente. totalScanX sagt, wo die Datei liegt, und fragt, ob sie gleich im Browser geöffnet werden soll. Eine ältere Fassung wird überschrieben; speichern Sie das Handbuch deshalb nach einem Update neu. Die Links im Inhaltsverzeichnis funktionieren auch in der Datei.
- **Erste Schritte**: zeigt die kurze Einstiegshilfe mit Scanner, aktivem Profil und den wichtigsten Tasten, die nach dem ersten Start einmalig als Meldung „totalScanX ist bereit“ erscheint.
- **Unterstützte Scanner**: zeigt eine Liste der Scanner, mit denen totalScanX bei Anwendern erfolgreich gescannt hat, sortiert nach Hersteller. Jede Zeile nennt Hersteller, Scanner und in Klammern die Anschlussart (WIA, TWAIN oder TWAIN 32 Bit), zum Beispiel „Canon \ CanoScan LiDE 400 (WIA)“. Mit dem Anfangsbuchstaben springen Sie zum Hersteller; Esc schließt. Die Liste wird bei jedem Öffnen aus dem Internet geladen. Ist der Server nicht erreichbar, sehen Sie die zuletzt geladene Liste mit ihrem Datum. Fehlt Ihr Scanner in der Liste, kann er trotzdem funktionieren.
  - **Meine Scanner hinzufügen**: totalScanX merkt sich ab Version 2026.12.11 auf Ihrem Computer jeden Scanner, mit dem ein Scan gelungen ist und der noch nicht in der Liste steht. Mit dieser Schaltfläche nehmen Sie ihn in die Liste auf. Vorher zeigt eine Rückfrage genau die Einträge, die hinzugefügt werden: Hersteller, Scanner und Anschlussart. Mit **Hinzufügen** werden sie übertragen und sind dann für alle Anwender sichtbar, mit **Abbrechen** oder Esc wird nichts hinzugefügt. Sobald der Server die Einträge bestätigt hat, löscht totalScanX sie auf Ihrem Computer. Klappt die Übertragung nicht, bleiben sie gemerkt, und Sie können es später erneut versuchen.
- **Über**: Programmname, Versionsnummer und Copyright, dazu die Nutzungsbedingungen: totalScanX ist kostenlos und darf unverändert und unentgeltlich weitergegeben werden; für das Programm und die Scanergebnisse wird keine Haftung übernommen; es ist ein privates Projekt ohne Anspruch auf Hilfe oder Weiterentwicklung. Hilfe gibt es per E-Mail an totalScanX@nvda-nachhaltig.de. Der Text steht in einem schreibgeschützten Feld, das Sie mit den Pfeiltasten zeilenweise lesen. **E-Mail schreiben** öffnet Ihr E-Mail-Programm mit dieser Adresse; **Schließen** oder Esc schließt das Fenster. Die Versionsnummer ist das Datum der letzten Änderung im Format JJJJ.MM.TT; erscheinen an einem Tag mehrere Versionen, bekommt die spätere eine Zusatzzahl, zum Beispiel 2026.11.25.1. Außerdem steht dort die Adresse, unter der sich immer die neueste Version direkt herunterladen lässt: https://github.com/nvda-nachhaltig/totalScanX/releases/latest/download/totalScanX.exe. Die Schaltfläche **Download-Adresse kopieren** legt sie in die Zwischenablage, zum Beispiel für eine E-Mail an Bekannte.
- **Nach Updates suchen**: prüft die Veröffentlichungen auf GitHub (https://github.com/nvda-nachhaltig/totalScanX/releases). Gibt es eine neuere Version, fragt das Programm, ob es sie herunterladen und installieren soll. Was darin neu ist, steht nach dem Update in diesem Handbuch unter der Überschrift „Änderungsverlauf“; darauf weist auch die Meldung hin. Vorher werden ungespeicherte Dokumente abgefragt. Dann lädt es die neue Programmdatei (Esc bricht ab), beendet sich, ersetzt die Programmdatei und startet neu. Das dauert nach dem Beenden einige Sekunden. Lässt sich die Programmdatei nicht ersetzen, startet nach etwa zwei Minuten wieder die bisherige Version und meldet, dass das Update nicht installiert wurde. Die neue Version steht dort auch zum Herunterladen von Hand bereit: unter „Assets“ die Datei totalScanX.exe.
- **totalScanX entfernen vorbereiten**: trägt vor dem Löschen von totalScanX alles aus, was es in Windows eingerichtet hat (tsx-Dateien, Startmenü, Desktop, Scannertasten), öffnet den Programmordner im Explorer und beendet totalScanX. Ihre Dokumente und Einstellungen bleiben erhalten, ebenso ein in Windows installiertes Tesseract OCR. Wie Sie totalScanX vollständig entfernen, steht in Abschnitt 1 unter „Deinstallation“.

## 14. Protokolldatei

Das Programm schreibt standardmäßig **kein** Protokoll. Unter **Einstellungen > Allgemeine Einstellungen** lässt es sich mit dem Kontrollfeld **„Protokolldatei totalScanX.log schreiben“** einschalten. **Standard ist aus.** Das Ein- und Ausschalten gilt sofort, ohne Neustart; beim Einschalten werden Systemangaben und Scanner sofort ins Protokoll geschrieben. Das Protokoll hilft bei der Fehlersuche und kann im Problemfall an den Support geschickt werden.

**Startparameter `-log`:** Wird totalScanX mit dem Parameter `-log` gestartet, schreibt es in dieser Sitzung immer ein Protokoll, auch wenn es in den Einstellungen ausgeschaltet ist. Die Einstellung selbst bleibt dabei unverändert; beim nächsten normalen Start gilt wieder sie. Das ist für die Fehlersuche auf einem anderen Rechner gedacht: Sie müssen dort nichts umstellen. So geht es:

1. Drücken Sie **Windows+R**, um das Ausführen-Fenster zu öffnen.
2. Geben Sie den vollständigen Pfad zum Programm in Anführungszeichen ein, dahinter ein Leerzeichen und `-log`, zum Beispiel: `"C:\Programme\totalScanX\totalScanX.exe" -log`
3. Drücken Sie die **Eingabetaste**.

Alternativ legen Sie eine Verknüpfung an und hängen im Feld **Ziel** ` -log` an. Im Protokoll steht dann beim Start „(Startparameter -log)“. Statt `-log` werden auch `/log` und `--log` erkannt.

Ist es eingeschaltet, schreibt das Programm in **`totalScanX.log`** im Programmordner (falls dort nicht schreibbar: `%APPDATA%\totalScanX`). Die Datei wird fortlaufend ergänzt und enthält

- beim Start: Programmversion, Betriebssystem mit Version und 32/64 Bit, alle gefundenen Scanner mit Schnittstelle (WIA oder TWAIN) und den gewählten Scanner,
- beim Start außerdem, was jeder Scanner laut Treiber kann: Vorlagenglas, Einzug, beidseitiges Scannen, Auflösungen, Farbarten und Bildformate. Dafür wird nichts gescannt; die Angaben helfen bei der Fehlersuche und bei der Unterstützung weiterer Scanner,
- jeden Scan (Schnittstelle, Auflösung, Dauer, Größe), Erfassungen, Öffnen und Speichern von Dateien, Updates,
- alle **Fehler** mit Fehlertext und technischer Fehlerverfolgung, auch unerwartete,
- Ihre **Bedienung**: jede Tastenkombination und Sondertaste (zum Beispiel „Taste F4“, „Taste Strg+S“, „Taste Tab“) mit dem Element, in dem der Fokus stand, jeden Menübefehl, jede gedrückte Schaltfläche, jedes ein- oder ausgeschaltete Kontrollkästchen und jede Auswahl in Listen,
- jedes **Dialog- und Meldungsfenster** mit Titel, Meldungstext und Ihrer Antwort (OK, Ja, Nein, Abbrechen),
- alle **Ansagen**, die das Programm gemacht hat (Statusleiste und NVDA),
- jeden **Profilwechsel** und jede **geänderte Einstellung** (alter und neuer Wert),
- die **einzelnen Schritte einer Erfassung**: die Einstellungen des verwendeten Profils, Scan, Ausrichtung (Drehung), Entsprenkeln, die gewählte Erkennungssprache samt Konfidenzwerten, Dauer und Zahl der erkannten Wörter je Seite,
- beim Start außerdem die Größe der Sprachdaten (Deutsch, Englisch),
- zu den **Scannertasten**: für welche Tasten sich totalScanX beim Scanner angemeldet hat, wohin Windows die Tasten laut Treiber schickt, welche anderen Scanprogramme bei Windows für die Tasten eingetragen sind und ob sie laufen, sowie jeder Tastendruck, der bei totalScanX ankommt,
- beim Beenden: ob noch Hilfsprogramme oder Hintergrundaufgaben laufen und ob ein anderes Programm noch Dateien des Programms geöffnet hält. Kurz nach dem Beenden wird außerdem eingetragen, welches Programm in diesem Moment noch temporäre Programmdateien geöffnet hat und ob sie vollständig gelöscht werden konnten. Übrig gebliebene Dateien räumt totalScanX danach selbst auf. Außerdem steht dort, welche Dateien beim Beenden aus dem temporären Ordner verschoben wurden, weil ein anderes Programm sie noch benutzte. Das hilft, wenn beim Schließen die Meldung „Failed to remove temporary directory“ erscheint.

Der **Inhalt Ihrer Dokumente und getippte Buchstaben werden nicht protokolliert**; Zeichen, die Sie nur eintippen, und der erkannte Text bleiben außen vor. Aufgezeichnet werden nur Sondertasten und Tastenkombinationen sowie Wortanzahlen.

Bitte schicken Sie bei Problemen diese Datei mit.

## 15. Scanner: WIA und TWAIN

- **WIA** wird von fast allen Heimscannern unterstützt und ist die Standardschnittstelle von totalScanX.
- Manche Scanner mit neuerem WIA-Treiber geben das Bild nur über die Scanschnittstelle heraus, die auch die Windows-eigenen Scanprogramme verwenden. totalScanX erkennt das selbst und scannt dann auf diesem Weg; Sie müssen nichts einstellen. Der erste Scan nach dem Einschalten kann dabei etwas länger dauern, weil der Scanner seine Lampe aufwärmt.
- **TWAIN** wird ebenfalls unterstützt (Scan ohne Treiberoberfläche), sowohl mit 64-Bit- als auch mit 32-Bit-TWAIN-Treibern. Viele Scannertreiber bringen nur ein 32-Bit-TWAIN-Modul mit, das ein 64-Bit-Programm nicht direkt laden kann. Für solche Treiber startet totalScanX bei jedem Scan ein kleines mitgeliefertes 32-Bit-Hilfsprogramm, das nach dem Scan wieder endet; Sie müssen dafür nichts einrichten. Gibt es einen Treiber in beiden Bitbreiten, verwendet totalScanX den 64-Bit-Treiber. Den TWAIN-Quellenverwalter, den Windows in der 64-Bit-Fassung nicht mitbringt, enthält totalScanX selbst (TWAIN Working Group, freie Lizenz LGPL); ein Scanner mit TWAIN-Treiber erscheint deshalb auch dann in der Geräteauswahl, wenn sonst kein Programm auf dem Rechner TWAIN eingerichtet hat. Welche TWAIN-Treiber auf dem Rechner liegen, steht im Protokoll. Geprüft ist der TWAIN-Scan mit einem Scanner mit 64-Bit-TWAIN-Treiber und mit einem Buchscanner mit 32-Bit-TWAIN-Treiber. Liefert der Treiber nach drei Minuten kein Bild, bricht totalScanX mit einer Meldung ab. Der erste Scan nach einer längeren Pause kann gut eine Minute dauern, weil der Scanner seine Lampe aufwärmt; danach geht es deutlich schneller. Manche TWAIN-Treiber zeigen beim Scannen ein eigenes Fortschrittsfenster ohne Titel, das kurz in den Vordergrund kommt; danach kommt totalScanX von selbst wieder nach vorn. Zeigt ein TWAIN-Treiber trotzdem ein Fortschrittsfenster, blendet totalScanX es aus; es bekommt auch nicht den Fokus. Meldungen des Treibers, etwa bei einem Papierstau, bleiben sichtbar, damit Ihr Screenreader sie vorlesen kann.
- Angeboten werden nur Scanner, die gerade erreichbar sind. Ein TWAIN-Treiber bleibt installiert, auch wenn der Scanner ausgeschaltet oder nicht angeschlossen ist; totalScanX fragt deshalb bei jedem TWAIN-Treiber kurz nach, ob sein Gerät bereit ist, und lässt ihn sonst weg. Das gilt auch für Treiber, die statt „nicht erreichbar“ einen Speicherfehler melden, wenn ihr Scanner abgezogen ist. Schalten Sie den Scanner ein und öffnen Sie die Geräteauswahl erneut, erscheint er wieder.
- Beide Schnittstellen erscheinen in der Geräteauswahl; dasselbe Gerät kann doppelt auftauchen, zum Beispiel als „(WIA)“ und als „(TWAIN)“. Ist der gewählte Scanner über seine Schnittstelle gerade nicht erreichbar, derselbe Scanner aber über die andere, verwendet totalScanX diese und sagt zum Beispiel „Scanner CanoScan LiDE 300 (WIA) ist bereit.“ Ihre Wahl in der Geräteauswahl bleibt dabei gemerkt: Ist die gewählte Schnittstelle wieder erreichbar, gilt wieder sie.
- Bei der Suche prüft totalScanX jeden TWAIN-Treiber kurz. Manche Treiber, etwa die Scantreiber von Netzwerkdruckern, zeigen dabei eine eigene Meldung an. totalScanX schließt solche Meldungen bei der Suche von selbst. Antwortet ein Treiber trotzdem nicht oder scheitert er erst nach langer Wartezeit, etwa weil der Drucker ausgeschaltet ist, merkt sich totalScanX ihn und überspringt ihn bei allen weiteren Suchen; das steht im Protokoll. Findet totalScanX sonst keinen Scanner, prüft es Treiber, die nur zu langsam waren, doch noch einmal. Soll ein übersprungener Treiber wieder geprüft werden, löschen Sie die Datei twain_skip.json im Ordner %APPDATA%\totalScanX.

## 16. Tastenübersicht

- F1, Handbuch
- Strg+F1, Handbuch als Datei speichern
- F2, Mit KI bearbeiten (Zusammenfassen, Fragen, Übersetzen …)
- F3, Brief auf einen Blick (Absender, Datum, Art, Betrag, Frist)
- F4, Seite erfassen
- Leertaste (nur im Nur-Lese-Modus), Seite erfassen
- Esc (während einer Erfassung), Erfassung abbrechen
- Strg+Umschalt+F4, Erfassen und aktuelle Seite ersetzen
- Strg+Umschalt+F3, Schnellvorschau (nur den oberen Teil scannen)
- Strg+Umschalt+Y, Spalten erkennen ein/aus
- Alt+S, A, Ausrichtung der eingelegten Seite prüfen
- F7, In allen Dokumenten suchen
- F8, Als Hörfassung speichern (MP3 oder WAV)
- F9, Lesezeichen verwalten
- Strg+F9, Lesezeichen einfügen
- Strg+N, Neues Dokument
- Strg+O, Öffnen
- Strg+S, Speichern
- Strg+Umschalt+S, Seiten speichern
- Strg+P, Drucken (Text oder Bild)
- Strg+F4, Dokument schließen
- Strg+F6, Dokument umschalten
- Alt+F4, Beenden
- Strg+Z, Rückgängig
- Strg+X, Ausschneiden
- Strg+C, Kopieren
- Strg+V, Einfügen
- Strg+A, Alles markieren
- Strg+F, Suchen
- Strg+Umschalt+F, Weitersuchen
- Strg+H, Ersetzen
- Strg+Leertaste (nur im Bearbeitungsmodus), Doppelte Leerzeichen entfernen
- Strg+Umschalt+Leertaste, Leerzeilen entfernen
- Strg+E, Bearbeitungsmodus ein/aus
- Strg+Eingabe, Seitenumbruch einfügen
- Strg+Umschalt+Entf, Seitenumbruch löschen
- Strg+Entf, Seite löschen
- Strg+Bild ab, nächste Seite
- Strg+Bild auf, vorherige Seite
- Strg+Umschalt+Bild ab, letzte Seite
- Strg+Umschalt+Bild auf, erste Seite
- Strg+G, Gehe zu
- Strg+Umschalt+V, Text- oder Originalansicht
- Strg+Umschalt+R, Bild nach rechts drehen
- Strg+Umschalt+Q, Bild nach links drehen
- Strg+Plus, Zoom größer
- Strg+Minus, Zoom kleiner
- Strg+Umschalt+W, auf Seitenbreite zoomen

## 17. Fehlersuche

- „Kein Scanner gefunden“: Kabel, Einschalten, Transportsicherung entriegeln, Treiber, andere Scanprogramme schließen; dann „Erneut suchen“. Mit „Abbrechen“ arbeiten Sie ohne Scanner weiter.
- „Der Scannerkopf ist gesperrt“: Mechanische Transportsicherung am Scanner entriegeln, Scanner aus- und einschalten.
- Scan schlägt gelegentlich fehl: Das Programm versucht es einmal erneut. Scanner kurz warten lassen; im Protokoll steht der Fehlertext.
- Text ist Buchstabensalat: Meist falsch ausgerichtete Vorlage; das Programm dreht automatisch. Sonst Auflösung erhöhen oder „Ausrichtung der eingelegten Seite prüfen“ nutzen. Bei aufgeschlagenen Heften oder Büchern (zwei Seiten nebeneinander) „Doppelseite in zwei Seiten teilen“ einschalten oder mit dem Profil „Erfassen mit KI“ erfassen.
- Tesseract OCR lässt sich nicht laden: Internetverbindung prüfen. Meldet totalScanX, dass es in seinen eigenen Ordner nicht schreiben darf, totalScanX.exe in einen Ordner wie C:\totalScanX verschieben. Ist Tesseract OCR nach dem Laden wieder verschwunden, hat es vermutlich ein Virenschutzprogramm entfernt; dort den Ordner von totalScanX als Ausnahme eintragen.
- Fehlende Sprachdaten: Werden vor dem Scan zum Download angeboten (Internet nötig).
- „Der Scanner ist gerade belegt“: Ein anderes Programm oder ein zweiter Treiber desselben Scanners greift gerade darauf zu. totalScanX versucht es von selbst eine halbe Minute lang erneut. Kommt die Meldung trotzdem, andere Scanprogramme schließen, den Scanner aus- und wieder einschalten und erneut scannen.
- Der Scan läuft endlos, es kommt nur „Scanne“ oder „Der Scanner arbeitet seit … Sekunden. Vermutlich wärmt die Lampe noch auf“: Beim ersten Scan nach dem Einschalten zuerst bis zu zwei Minuten warten. Manche Scanner, etwa das Plustek OpticBook, wärmen so lange ihre Lampe auf, bevor sie losfahren. Wird es Ihnen zu lang, Esc drücken. Esc wirkt auch, wenn der Scannertreiber ein eigenes Fenster in den Vordergrund gebracht hat. Antwortet der Scannertreiber auch dann nicht, gibt totalScanX den Scan auf und sagt, dass der Treiber nicht mehr antwortet: bei WIA 45 Sekunden nach Esc, bei TWAIN zweieinhalb Minuten nach Esc, weil der TWAIN-Treiber die Lampe noch fertig aufwärmt. totalScanX bleibt bedienbar und lässt sich beenden. Hängt der Treiber beim Beenden noch, wartet totalScanX bis zu zehn Sekunden mit ausgeblendetem Fenster und beendet sich dann sofort. Danach den Scanner aus- und wieder einschalten und totalScanX neu starten. Tritt das immer wieder mit derselben Anschlussart auf (zum Beispiel TWAIN), unter **Geräteauswahl** denselben Scanner mit der anderen Anschlussart (WIA) wählen.
- Die Erkennung einer Seite dauert ungewöhnlich lange: Nach 30 Sekunden erkennt totalScanX die Seite von selbst ohne Spalten. Esc bricht jederzeit sofort ab.
- Handschrift wird nicht oder nur als Buchstabensalat erkannt: Die normale Texterkennung liest keine Handschrift. Die Seite mit dem Profil „Erfassen mit KI“ erfassen oder neu erkennen lassen (Abschnitt 4, Handschrift lesen).
- KI antwortet nicht / nicht eingerichtet: Einstellungen > Lokale KI installieren wählen.
- Die Scannertasten lösen auch nach „Bei Windows eintragen“ nichts aus: Manche allgemeinen Treiber, die Windows selbst einrichtet, geben Tastendrücke überhaupt nicht weiter. Abhilfe: den Treiber für genau dieses Scannermodell von der Internetseite des Herstellers installieren, totalScanX neu starten und die Tasten erneut eintragen.
- Eine Scannertaste löst in totalScanX nichts aus: Bei manchen Scannern schickt Windows den Tastendruck nur an ein fest eingestelltes Programm. Abhilfe: totalScanX auf der Registerkarte Scannertasten mit „Bei Windows eintragen“ als Programm für die Tasten eintragen (Abschnitt 11). Falls das nicht hilft: Unter Windows in den Eigenschaften des Scanners (Systemsteuerung > Geräte und Drucker > Rechtsklick auf den Scanner > Scannereigenschaften) auf der Registerkarte „Ereignisse“ nacheinander jede Taste auswählen und „Keine Aktion durchführen“ bzw. „Kein Programm starten“ wählen. Läuft ein Hilfsprogramm des Scannerherstellers für die Tasten, dieses beenden. Danach totalScanX neu starten. Ob ein Tastendruck ankommt, steht im Protokoll (Abschnitt 14) als „WIA-Ereignis empfangen“.
- Ein Tastendruck am Scanner startet zusätzlich ein anderes Scanprogramm: Windows meldet jeden Tastendruck an alle Programme, die sich dafür eingetragen haben; totalScanX kann das nicht verhindern. Abhilfe: Unter Windows in den Eigenschaften des Scanners (Systemsteuerung > Geräte und Drucker > Rechtsklick auf den Scanner > Scannereigenschaften) auf der Registerkarte „Ereignisse“ für die Taste „Kein Programm starten“ wählen, oder das andere Programm schließen bzw. dort die Scannertasten abschalten.
- Meldung „Die Erkennung ist unsicher“: Seite gerade und vollständig auflegen, Deckel schließen, bei kleiner Schrift die Auflösung im Profil erhöhen; oder die Seite mit der lokalen KI neu lesen lassen.
- Hörfassung: keine oder nur englische Stimme: In den Windows-Einstellungen unter Zeit und Sprache > Sprachausgabe eine deutsche Stimme hinzufügen.
- „In allen Dokumenten suchen“ findet nichts: Durchsucht wird nur der Ordner für Ihre Dokumente (Einstellungen > Allgemeine Einstellungen) mit Unterordnern, und nur .tsx- und .txt-Dateien.
- Meldung „Update nicht installiert“, oder totalScanX fragt nach dem Update immer wieder nach demselben Update: Windows neu starten und danach Hilfe > Nach Updates suchen wählen. Fragt eine Version bis 2026.12.29 beim Start zuerst nach dem Update, dort „Nein“ wählen, die Frage nach den Verknüpfungen beantworten, Windows neu starten und das Update erst dann bestätigen.
- Etwas anderes: Datei `totalScanX.log` ansehen und weitergeben.

---

## Änderungsverlauf

### Version 2027.01.01

- Das Profil „Erfassen im Hintergrund“ ist entfallen, denn totalScanX erfasst mit jedem Profil im Hintergrund. Haben Sie es zuletzt benutzt, geändert oder auf eine Scannertaste gelegt, bleibt es als eigenes Profil erhalten. Soll der Cursor nach dem Erfassen an der Lesestelle bleiben, stellen Sie das im Profil unter „Nach dem Erkennen“ ein. Im Menü Profil rücken die folgenden Profile um eine Ziffer auf, „Nur Bild erfassen“ hat jetzt zum Beispiel die 4.
- Neu im Menü Bearbeiten: „Leerzeilen entfernen“ (Strg+Umschalt+Leertaste) entfernt im ganzen Dokument alle Leerzeilen am Anfang und Ende der Seiten und verkürzt mehrere Leerzeilen in der Mitte auf eine. Der bisherige Menüpunkt „Kopf- und Fußzeilen entfernen“ ist darin enthalten: Die beiden Felder dafür sind ausgeschaltet und lassen sich bei Bedarf einschalten.
- Hilfe > Über nennt jetzt die Adresse, unter der sich immer die neueste Version direkt herunterladen lässt. Mit der Schaltfläche „Download-Adresse kopieren“ kommt sie in die Zwischenablage, zum Beispiel zum Weitergeben per E-Mail.
- Das Update beim Start wird jetzt zuverlässig installiert. Bisher konnte totalScanX nach dem „Ja“ unsichtbar weiterlaufen, wenn noch die Frage nach den Verknüpfungen oder die Meldung „totalScanX ist bereit“ ausstand. Dann startete wieder die alte Version und fragte erneut nach demselben Update.
- Lässt sich ein Update nicht installieren, sagt totalScanX das beim nächsten Start und nennt, was zu tun ist.

### Version 2026.12.29

- totalScanX spricht nur noch über NVDA, solange es im Vordergrund ist. Arbeiten Sie während einer langen Aufgabe in einem anderen Programm, stören dort keine Zwischenmeldungen mehr.
- Neu erkennen für das ganze Dokument: Brechen Sie mit Esc ab, bleiben die schon fertigen Seiten erhalten. Die Zwischenansagen nennen jetzt auch die Seite, zum Beispiel „Seite 40 von 76“.
- Die Meldung über ein Update nennt jetzt, wo Sie danach nachlesen können, was neu ist: im Handbuch unter der Überschrift „Änderungsverlauf“.
- „Erfassen mit KI“ und „Neu erkennen“ brechen nicht mehr mit der Meldung „prediction aborted, token repeat limit reached“ ab, wenn die KI endlos dasselbe Zeichen schreibt. totalScanX liest die Stelle bis zu zweimal mit leicht verändertem Bild neu.
- Neu erkennen für das ganze Dokument: Misslingt eine Seite, gehen die anderen nicht mehr verloren. Die Seite behält ihren bisherigen Text, und am Ende wird sie genannt.
- „Erfassen mit KI“ und „Neu erkennen“ lesen breite Seiten mit Fotos und mehreren Spalten deutlich genauer. totalScanX trennt jetzt auch Fotos, Bildunterschriften und Spalten voneinander, lässt leere Ränder und Schnittmarken weg und gibt der KI die Schrift größer. Eine breite Seite kann dadurch etwas länger dauern.
- Leere Bereiche einer Seite hinterlassen im Text der KI keine überflüssigen Zeichen wie „```markdown“ mehr.
- Neu im Menü Bearbeiten: „Doppelte Leerzeichen entfernen“ (Strg+Leertaste) ersetzt im ganzen Dokument doppelte Leerzeichen durch ein einziges und meldet, wie viele Stellen es waren.
- Unter dem Text von „Erfassen mit KI“ steht kein Abschnitt „Bitte prüfen“ mehr. Die zusätzliche Prüfung entfällt, dadurch ist die Seite auch etwas schneller fertig.

### Version 2026.12.26

Neue Funktionen:

- Die Texterkennung Tesseract OCR wird nicht mehr in Windows installiert, sondern in den Ordner von totalScanX geladen. Administratorrechte sind dafür nicht mehr nötig. Ist Tesseract OCR schon installiert, wird es weiter benutzt.
- totalScanX legt auf Wunsch einen Eintrag im Startmenü und eine Verknüpfung auf dem Desktop an, mit einem Tastenkürzel zum Starten (vorgegeben Strg+Alt+T). Ab dem zweiten Start fragt das Programm einmal danach; ändern lässt es sich unter Einstellungen > Allgemeine Einstellungen.
- Strg+F1 (Hilfe > Handbuch als Datei speichern) speichert das Handbuch als Webseite „totalScanX Handbuch.html“ neben totalScanX, zum Lesen ohne das Programm, im Browser, zum Drucken oder Weitergeben.
- Hilfe > totalScanX entfernen vorbereiten trägt vor dem Löschen alles aus, was totalScanX in Windows eingerichtet hat (tsx-Dateien, Startmenü, Desktop, Scannertasten), und öffnet danach den Programmordner.
- PDF-Dateien mit Textebene, zum Beispiel Speisekarten, sind jetzt vollständig und zeilenweise gut zu lesen: Name, Kennzeichen und Preis stehen in einer Zeile, gesperrte Überschriften erscheinen als Wort, und Zeichen ohne hinterlegten Text sowie Text in Bildern liest totalScanX aus dem Seitenbild.
- Gescannte Speisekarten sowie Speisekarten und Preislisten in PDF-Dateien, die nur aus Bildern bestehen, werden ebenfalls zeilenweise geordnet: Nummer, Name, Kennzeichen für Allergene und Preis stehen in einer Zeile.
- Beim Öffnen einer PDF-Datei speichert totalScanX jetzt immer auch das Seitenbild. Damit funktioniert Erfassen > Neu erkennen für jede PDF-Datei.
- Der Text von „Erfassen mit KI“ wird auf fehlende und abweichende Zeilen geprüft; sie stehen am Ende der Seite unter „Bitte prüfen“.
- „Erfassen mit KI“ liest jetzt auch breite Seiten mit mehreren Spalten, zum Beispiel Speisekarten: totalScanX teilt sie an den Lücken zwischen den Spalten und gibt die Teile nacheinander an die KI. Wiederholt die KI immer wieder dieselben Zeilen, bricht totalScanX ab und streicht die Wiederholungen.
- Das Handbuch erklärt jetzt in Abschnitt 1 Schritt für Schritt, wie totalScanX zum Laufen gebracht wird (totalScanX.exe ist keine Installationsdatei, sondern schon das Programm) und wie es samt Tesseract OCR wieder entfernt wird.

Verbesserungen bei der Scannersuche:

- Die Scannersuche dauert nicht mehr jedes Mal fast eine halbe Minute, wenn der Scantreiber eines Netzwerkdruckers seinen Drucker nicht findet. totalScanX merkt sich einen solchen Treiber und überspringt ihn.
- Fehlt ein Scanner kurz in der Geräteliste von Windows, obwohl sein TWAIN-Treiber ihn erreicht, sieht totalScanX noch einmal nach, statt ihn aus der Auswahl zu nehmen.
- Wird die Geräteauswahl geöffnet, während die Suche vom Programmstart noch läuft, wartet totalScanX auf deren Ergebnis und sucht nicht ein zweites Mal.
- Manche Scanner, zum Beispiel Brother-Geräte im Netzwerk, melden Windows statt ihres Namens nur „No friendly name“. totalScanX nennt sie jetzt mit ihrer Gerätebeschreibung, etwa „Brother MFC-L2827DW LAN“, damit Sie Ihren Scanner erkennen.

### Version 2026.12.20

Dies ist die erste öffentliche Version von totalScanX.
