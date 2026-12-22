---
layout: post
title:  Little Navmap 3.2.5 veröffentlicht
date:   2026-12-22 12:00 +0100
categories: release
release-version: 3.2.5
---

<!-- ==================== DO NOT EDIT POST DATE AFTER RELASE ==================== -->

## Direkter Download

### Windows

[**► Little Navmap Windows 64-bit Installer - bevorzugt für Windows** - LittleNavmap-win64-3.2.5-Install - Exe](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-win64-3.2.5-Install.exe)<br/>
[► Little Navmap Windows 64-bit Zip - kann im portablen Modus ausgeführt werden - LittleNavmap-win64-3.2.5 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-win64-3.2.5.zip)

[► Little Navconnect Windows 32-bit Zip - erforderlich für die Verbindung mit FSX oder P3D - LittleNavconnect-win32-3.0.17 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavconnect-win32-3.0.17.zip)

### macOS

[**► Little Navmap Apple macOS - Universal Binary für Intel und Silicon** - LittleNavmap-macOS-3.2.5 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-macOS-3.2.5.zip)

### Linux

[**► Little Navmap Linux - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-3.2.5.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-26.04-3.2.5.tar.xz)<br/>
[**► Little Navmap Linux Debian Installationspaket - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-3.2.5-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-26.04-3.2.5-1_amd64.deb)

[► Little Navmap Linux - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-3.2.5.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-24.04-3.2.5.tar.xz)<br/>
[► Little Navmap Linux Debian Installationspaket - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-3.2.5-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-24.04-3.2.5-1_amd64.deb)

**[► Alternative Download-Speicherorte](https://albar965.github.io/downloads.html).**
Sieh in den Unterordnern nach Beta-, Entwicklungs- oder Release-Kandidaten.

<p style="color: #c00000; background: rgba(250, 220, 220, 0.5); font-size: 1em;">
  <b>
    <a style="color: #a00000;" href="https://albar965.github.io/littlenavmap-faq.html#windows-download">► Hier lesen, wenn du Probleme beim Herunterladen von Little Navmap für Windows hast</a><br>
    <a style="color: #a00000;" href="https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/INSTALLATION.html#macos">► Hier nachsehen, wenn du Probleme beim Ausführen von Little Navmap auf macOS hast</a>
  </b>
</p>


## Hinweise

**Dies ist eine stabile Version von Little Navmap, die mehrere Fehler behebt und Verbesserungen sowie
neue Funktionen hinzufügt.**

**Little Navmap basiert jetzt auf der Qt-6.12.1-Bibliothek, was bedeutet, dass eine neue Grundlage
verwendet wird. Diese Portierung war nötig, um Probleme zu lösen und sich an neue
Betriebssystemfunktionen anzupassen. Beachte, dass das langsame Herunterfahren der letzten
Beta-Versionen behoben wurde.**

**Im Vergleich zu Version 3.0.18 wurden das Menülayout und die Einstellungsseiten teilweise
geändert, verfeinert und neu strukturiert, um eine logischere Anordnung zu gewährleisten. Siehe
unten in den Abschnitten `Benutzeroberfläche` und `Optionen` für weitere Informationen. Verwende
die Suchfunktion im Optionsdialogfenster oben links, wenn du eine Einstellung nicht findest.**

**Das Bearbeiten von Objekten auf der Karte wurde verbessert und vereinfacht. Siehe Abschnitt
`Markierungen und Benutzerpunkte` unten.**

**Aktualisiere auch Little Navconnect und Little Xpconnect, wenn du eines davon verwendest.**

**Sieh dir
[Häufig gestellte Fragen - Das Programm ist langsam oder die Karte ruckelt](https://albar965.github.io/littlenavmap-faq.html#slow)
an, wenn du Leistungsprobleme beim Bewegen der Karte feststellst.**

**macOS:** Little Navmap wird jetzt als Universal Binary mit Intel- und Arm-Architekturen erstellt.
Rosetta wird nicht mehr benötigt, um Little Navmap oder Little Navconnect auszuführen.

**macOS:** Beachte, dass du **das Quarantäne-Flag löschen** musst, wenn du Little Xpconnect
aktualisierst. Siehe
[Little Navmap - Benutzerhandbuch - Quarantäne-Flag auf macOS löschen](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/XPCONNECT.html#clearing-the-quarantine-flag-on-macos).

**FSX oder Prepar3D:** Du musst die 32-Bit-Version von Little Navconnect herunterladen und
installieren
[LittleNavconnect-win32-3.0.17 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.1.beta/LittleNavconnect-win32-3.0.17.zip)
und dich darüber mit FSX oder Prepar3D verbinden. Siehe die Datei `README.txt` in
`LittleNavconnect-win32-3.0.17.zip`.

## Das Little Navmap Handbuch

**[Flying Low: The Little Navmap Handbook - Aktualisiert für Little Navmap 3.2 Versionen](https://flying-low.net/product/littlenavmap/)**

Meistere deine Flugplanung: Der umfassende illustrierte Leitfaden zu Little Navmap von Dave Britzius: 570+ Seiten – Version 1.2

## Änderungen von 3.0.18 zu 3.2.5

### Benutzerhandbuch

Aktualisierte Kapitel:

* [Optionen](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/OPTIONS.html)
* [Höhenprofil](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/PROFILE.html)
* [Markierungen](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/MAPMARKER.html)
* [Karte Drag-and-Drop-Bearbeitungsmodus](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/MAPFPEDIT.html)
* [Abflug- und Ziellandebahn](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/CUSTOMPROCEDURE.html)

### Benutzeroberfläche

* Little Navmap wechselt jetzt beim Start durch Drücken von `Ctrl` in einen sicheren Modus. Verwende
  dies, um Funktionen zu deaktivieren, von denen du glaubst, dass sie beim Laden Probleme
  verursachen könnten.
* Die meisten Dialogfenster haben jetzt Scrollbalken ähnlich wie der Optionsdialog. Vergrößere ein
  Fenster, wenn es zu klein ist, und beachte, dass du wahrscheinlich nach unten scrollen musst, um
  den gesamten Inhalt eines Dialogfensters zu sehen. Dies behebt Probleme mit Dialogen, die auf
  Displays mit niedriger Auflösung oder bei Verwendung eines hohen Skalierungsfaktors der
  Benutzeroberfläche Schaltflächen außerhalb des Bildschirms haben.
* Automatische Stiländerung für dunkle oder helle Systemstile im Menü `Fenster` -> `Stil` hinzugefügt.
  Die Standardeinstellung `Automatisch auswählen` verwendet Systemfarben, während `Fusion` seine
  eigenen hellen Farben verwendet. Der Stil `Dunkel` hat sich nicht geändert.
* Little Navmap verfügt jetzt über eine Zeitzonendatenbank, die verwendet wird, um Zeitzonen und
  Länder für Flugplätze in Informationen, Tooltips und der Statusleiste anzuzeigen.
* Zeitzone und Land werden jetzt in der Statusleiste angezeigt, während du mit der Maus über die
  Karte fährst.
* Korrigierte und neu organisierte Zeitanzeige in der Statusleiste.
* Konfigurationsoptionen für die Statusleiste hinzugefügt. Einzelne Felder und die Statusleiste können
  jetzt im Kontextmenü ausgeblendet werden. Vier verschiedene Zeitanzeigeoptionen können ausgewählt
  werden.
* Kleine Hinweise und Hilfetexte in der Statusleiste und anderen Tooltips hinzugefügt. Diese können
  in den Optionen auf der Seite `Anzeige und Text` durch Abwählen von
  `Hinweise zu Tooltips hinzufügen und Tooltips für Links anzeigen` deaktiviert werden.
* Verwendung von schwarzem (★) und weißem (☆) Stern zur Anzeige der Sternebewertung für Flugplätze,
  um die manchmal verwirrenden Striche zu vermeiden.
* Links sind jetzt in der gesamten Anwendung unterstrichen, um sie leichter erkennbar zu machen.
* Alle Tabellenansichten für Flugplan, Suche und Logbuchstatistiken werden zurückgesetzt. Passe die
  Tabellen nach Bedarf durch Größenänderung und Verschieben der Spalten in der Kopfzeile an.
* Flugplan- und andere Bearbeitungsaktionen geändert. Tastenkürzel von `Return` auf `Ctrl+E` geändert,
  um Flugplan-Wegpunkte, Benutzerpunkte und Logbucheinträge in Tabellen zu bearbeiten.
* Das Tastenkürzel `Return` ist jetzt in allen Tabellen einheitlich und zeigt Elemente auf der Karte
  und im Informationsfenster an.
* Doppelklicke auf eine Tabellenzelle in der Bemerkungsspalte der Flugplantabelle, um sie inline zu
  bearbeiten.
* Links wie `Hervorhebungen entfernen` in Informationen sind jetzt ausgegraut (deaktiviert), wenn
  keine Hervorhebungen vorhanden sind.
* Informationstooltips für Flugplätze und Abflugparkpositionen in der Flugplankopfzeile und den
  Links im Verfahrenssuch-Tab hinzugefügt. Fahre mit der Maus über einen der blau unterstrichenen
  Links, um Flugplatz- oder Parkinformationen zu sehen.
* Tastaturmodifikatoren für macOS angepasst und Tooltips korrigiert, um `Ctrl` oder `Command`
  anzuzeigen.
* Jetzt wird ein `A` in der Titelleiste des Fensters hinzugefügt, um die empfohlene automatische
  Navdata-Auswahl anzuzeigen.
* Das Verhalten der Tastenkürzel hat sich geändert: Ein zweites Drücken einer Funktionstaste schließt
  das aktive Dock wieder. Beispiel: Drücken von F4 zeigt das Such-Dock-Fenster, aktiviert den
  Flugplatzsuch-Tab und fokussiert das oberste Eingabefeld. Erneutes Drücken von F4 schließt das
  Dock-Fenster. [#1314](https://github.com/albar965/littlenavmap/issues/1314)
* Tastenkürzel für mehr Logik geändert: `Ctrl+Alt+A` ist jetzt Menü `Ansicht` -> `Flugplätze` ->
  `Flugplätze anzeigen` und `Ctrl+Alt+H` ist jetzt Menü `Karte` -> `Karte folgt Benutzerflugzeug`.
* Startmeldungen zum Splashscreen hinzugefügt, um den Fortschritt anzuzeigen.
* Das Änderungsprotokoll öffnet jetzt die Github-Release-Seite, wenn eine Versionsänderung erkannt
  wird.
* Verbesserungen für Tooltips. Falsch platzierte Informationen, falsche Zeilenumbrüche und mehr
  behoben. Tooltip-Größe reduziert und Hilfshinweise hinzugefügt.
* Brasilianisch-portugiesische Übersetzung von Ricardo aktualisiert.
* Italienische Übersetzung von Flavio aktualisiert.
* Russische Übersetzung von Victor und spanische Übersetzung von José hinzugefügt.
* Weitere Verbesserungen an Menüs, Tooltips und Anzeige.

### Optionen

* Das Optionsdialogfenster blockiert die Hauptanwendung nicht mehr. Das bedeutet, dass du es zur
  Seite schieben und deine Änderungen sofort testen kannst. Die Schaltfläche `Schließen` in den
  Optionen fragt nach dem Anwenden von Änderungen, falls welche vorhanden sind. Optionsänderungen,
  die einen Neustart erfordern, werden erkannt und Little Navmap fragt beim Anwenden von Änderungen
  nach einem Neustart.
* `Kartenanzeige-Skalierung` auf der Optionsseite `Kartenanzeige` hinzugefügt, um die Skalierung
  aller Objekte, Beschriftungen und Symbole zu ändern. Dies hilft, Probleme mit Displays mit hoher
  Dichte zu vermeiden, und ermöglicht es dir, die Kartenskalierung unabhängig von der
  Betriebssystemskalierung zu ändern.
* Eine separate Kartenskalierung für die Webanzeige findest du in den Optionen auf der Seite
  `Webserver`. Dies kann helfen, wenn du den Webserver mit einem Browser auf Displays mit hoher
  Dichte verwendest, während Little Navmap auf einem normalen Display läuft.
* Option für erhöhte Genauigkeit für Szenerie- und Verfahrensentwickler auf der Optionsseite
  `Einheiten` hinzugefügt. Dies zeigt mehr Dezimalstellen für Messlinien, Flugplanlinien und
  Entfernungsringe an. [#1249](https://github.com/albar965/littlenavmap/issues/1249)
* Einstellung für die Linienbreite des MORA-Rasters in den Optionen auf der Seite
  `Kartenanzeige-Objekte` hinzugefügt.
* Optionsseiten für ein logischeres Layout neu organisiert. Einstellung für den Kartenthema-Pfad auf
  die Seite `Kartenthemen` verschoben. Optionen `Cache und Dateien` nach `Erweitert`, `Kartenoptionen`
  nach `Kartenoptionen und Beschriftungen` und `Kartentasten` nach `Kartenthema-Tasten` verschoben.
  Neue Seiten `Kartenschrift und Skalierung`, `Höhenprofil` und `Höhendaten` hinzugefügt. Verwende
  die Suchfunktion im Optionsdialogfenster oben links, wenn du eine Einstellung nicht findest.
* Erweiterte und selten verwendete Einstellungen für Kartenanzeige-Cache, GLOBE-Cache,
  Wetteradressen, User-Agent und mehr auf die Optionsseite `Erweitert` verschoben.
* Neue Optionsseite für die Flugplatzanzeige `Kartenanzeige Flugplätze` hinzugefügt, einschließlich
  Baum für Beschriftungs- und Objektoptionen. Diese enthält jetzt alle Einstellungen zur
  Flugplatzanzeige auf einer Seite.
* Text-Hintergrundoption für Lufträume auf der Seite `Kartenanzeige-Objekte` hinzugefügt.
  [#1313](https://github.com/albar965/littlenavmap/issues/1313)
* Text-Hintergrundoption für Rollwege und Landebahnen im Flugplatzdiagramm auf der Seite
  `Kartenanzeige Flugplätze` hinzugefügt. [#1313](https://github.com/albar965/littlenavmap/issues/1313)
* Option für Pufferradius im Höhenprofil auf der Seite `Höhenprofil` hinzugefügt. Dieser wird zur
  Berechnung des hellgrünen Hintergrunds im Höhenprofil verwendet. Siehe Abschnitt `Höhenprofil`
  unten.
* Option für separate Flugplansymbolgröße auf der Seite `Karte Flugplan` hinzugefügt. Flugplan- und
  Beschriftungssymbolgrößen werden jetzt mit allgemeinen Flugplatz- und Navigationshilfe-Symbol- und
  Beschriftungsgrößen kombiniert.
* Option zum Ausblenden von nächsten und interpolierten METAR-Meldungen aus Tooltips oder
  Informationen in den Optionen auf der Seite `Wetter` hinzugefügt.
* Texte verfeinert und mehr Hinweise sowie weitere Verbesserungen der Benutzeroberfläche hinzugefügt.

### Flugplan

* Das Bearbeitungsdialogfenster für Flugplan-Wegpunkte (`Flugplanposition bearbeiten` und
  `Bemerkungen zur Flugplanposition bearbeiten` aus Kontextmenüs) blockiert die Anwendung nicht mehr.
  Die Änderungen werden beim Schließen oder Verlassen des Fensters angewendet.
* Flugplan-Wegpunkte sind jetzt durch `Alt+Klick` oder über das Kartenkontextmenü bearbeitbar.
  `Entf+Klick` löscht Wegpunkte von der Karte. [#1168](https://github.com/albar965/littlenavmap/issues/1168)
* Inline-Bearbeitung von Bemerkungen in der Flugplantabelle hinzugefügt. Doppelklick auf die
  Bemerkungsspalte öffnet den Inline-Editor in der Tabelle. Verlassen des Bearbeitungsfelds oder
  Drücken von `Esc` speichert die Änderungen. Drücken des Bearbeitungskürzels `Ctrl+E` öffnet das
  Bearbeitungsdialogfenster. Beachte, dass das Dialogfenster bei bestimmten Flugplanänderungen
  geleert wird. [#1350](https://github.com/albar965/littlenavmap/issues/1350) und
  [#1349](https://github.com/albar965/littlenavmap/issues/1349)
* Bearbeitung der Multiexport-Konfiguration geändert. Die Tabelle kann jetzt Zellen anstelle von
  Zeilen auswählen. Funktionen `Zurücksetzen ...` und `Bearbeiten ...` basieren jetzt auf der
  ausgewählten Zelle. Drücke das Bearbeitungskürzel `Ctrl+E` oder doppelklicke auf eine Zelle, um
  einen Pfad oder ein Muster inline zu bearbeiten.
* CSV-Flugplan-Exportformat zum Multiexport, Menü `Datei` -> `Flugplan in andere Formate exportieren`
  und dem Kontextmenü der Flugplantabelle unter `Mehr` -> `Flugplan als CSV exportieren` hinzugefügt.
  Dies speichert alle Informationen unabhängig von Spaltenreihenfolge und Sichtbarkeit in der
  Flugplantabelle. Das Kopieren der Tabelle in die Zwischenablage verwendet weiterhin das alte
  Verhalten und lässt ausgeblendete Spalten weg. [#1345](https://github.com/albar965/littlenavmap/issues/1345)
* Ein eigenes SimBrief-Exportdialogfenster mit Flugplanübersicht, optionalen Feldern für Fluggesellschaft
  und Flugnummer sowie Zwischenablage-Export hinzugefügt. Danke an Justin
  [6639835](https://github.com/6639835) für die Änderung.
* Echte Ortszeitanzeige im Tab Flugzeugfortschritt hinzugefügt. Echte Ortszeit kann für Ziel, obersten
  Steigpunkt, obersten Sinkpunkt und den nächsten Wegpunkt angezeigt werden. Die Anzeige ist
  standardmäßig ausgeschaltet. Aktiviere sie im Menü `Werkzeuge` -> `Anzeigeoptionen Flugzeugfortschritt`
  oder über die Konfigurationsschaltfläche im Fortschritts-Tab.
* Routenstring-Beschreibung kann jetzt auch Benutzerpunkte neben normalen Navigationshilfen abgleichen.
  Das Lesen und Schreiben einer Beschreibung berücksichtigt jetzt Benutzerpunkte der Typen `DME`,
  `NDB`, `Funkfeuerbereich`, `TACAN`, `VORDME`, `VORTAC`, `VOR`, `VRP` und `Wegpunkt`. Option
  `Benutzerpunkte lesen und schreiben` im Untermenü `Mehr` hinzugefügt.
  [#1288](https://github.com/albar965/littlenavmap/issues/1288)
* Kontextmenüs für flugplanbezogene Abflug- und Zielaktionen überarbeitet. Menüpunkte
  `Landebahn auswählen ...` entfernt. Landebahnen können jetzt in einem Dialogfenster ausgewählt
  werden, nachdem ein Flugplatz über `Flugplatz auswählen ... als Abflug ...` oder
  `Flugplatz auswählen ... als Ziel ...` gewählt wurde. Dies schließt zusätzliche Wegpunkte für
  Abflug- und Anflugführung ein. Verwechsle dies nicht mit der Abflugparkposition.
* Das Landebahnauswahldialogfenster zeigt jetzt immer den Flugplatz an, mit dem eine Abfluglandebahn,
  Anfluglandebahn oder Verfahren gelöscht werden können. Die Option `Nicht erneut anzeigen` im
  Landebahnauswahldialog kann verwendet werden, um das Dialogfenster zu überspringen. Abflug- oder
  Anfluglandebahnen können weiterhin über das Kartenkontextmenü ausgewählt werden, nachdem ein
  Abflug- oder Ankunftsflugplatz zugewiesen wurde.
* Download für Nordamerikanische Tracks an neue URL und von der FAA geändertes JSON-Format angepasst.
* Parameter `AIRCRAFTTYPE` zum Muster für Flugplandateinamen hinzugefügt, das in den Optionen auf der
  Seite `Dateien` geändert werden kann. Das Schlüsselwort `AIRCRAFTTYPE` wird im Dateinamenmuster
  durch den ICAO-Typbezeichner wie `B738` für Flugzeuge ersetzt. Klicke auf `Vollständiges Muster` in
  den Optionen auf der Seite `Datei`, um ein Dateimuster auszuwählen, das alle Flugplanparameter
  enthält.
* Automatisches Speichern der Flugzeugspur hinzugefügt. Das Zeitintervall kann in den Optionen auf der
  Seite `Dateien` geändert werden. [#1366](https://github.com/albar965/littlenavmap/issues/1366)
* Laden von GFP-Flugplänen behoben. Verfahren und Landebahnen werden jetzt erkannt. Flugplätze aus
  gespeicherten Benutzerwegpunktformaten werden jetzt aufgelöst.
* Export `GTNXi with user defined waypoints.gfp` speichert jetzt auch Abflug und Ziel als Koordinaten.
* Wegpunktname für MSFS auf 7 Zeichen reduziert, um zu vermeiden, dass die Magenta-Linie nicht
  angezeigt wird. Region und Flugplatz werden jetzt bei Benutzerpunkten im MSFS-Export weggelassen.
* Problem behoben, bei dem Verfahren fälschlicherweise für Hubschrauberlandeplätze gefunden wurden.
  Beispiel: WN70 wählte versehentlich Verfahren von KOLM aus. Hubschrauberlandeplätze und geschlossene
  Flugplätze werden jetzt ausgeschlossen, wenn versucht wird, Flugplätze zwischen Simulator und
  Navdata abzugleichen.
* Fehlende Verfahren für Flugplatz UBBQ behoben, bei dem Referenzpunkte in Simulator und Navdata weit
  auseinanderliegen.
* Aufräumen im Kontextmenü: Untermenüs `Dateien` und `Mehr` zur Flugplantabelle hinzugefügt und
  weniger verwendete Menüpunkte dorthin verschoben.

### Flugzeugleistung

* Eine gespeicherte Leistungssammlung wird jetzt fortgesetzt, auch wenn Little Navmap neu gestartet
  wird. Sobald eine Sitzung beendet ist, wird sie bei einem neuen Flug nicht mehr geändert, auch
  nicht nach einem Flugzeugwechsel oder Neustart von Little Navmap. Die
  Leistungssammlungssitzung muss manuell zurückgesetzt werden, um die Sammlung zu starten.
* Der Treibstoffzähler im Tab `Treibstoffbericht` stoppt jetzt nach der Landung, wenn der Zustand
  `Beendet` erreicht wurde, und behält seinen Wert, auch beim Neustart von Little Navmap.
* Defekten Link zur ICAO-Flugzeugtypbezeichnersuche im Dialogfenster `Flugzeugleistung bearbeiten`
  aktualisiert. [#1311](https://github.com/albar965/littlenavmap/issues/1311)
* Navdata- und Simulator-Metadaten werden jetzt zur Kopfzeile in LNMPERF-Dateien hinzugefügt.
* Problem behoben, bei dem Leistungsdateien mit zusätzlichen Elementen nicht geladen wurden.

### Karte

Siehe auch Abschnitt `Optionen` oben für neue Einstellungen zur Kartenanzeige.

* Neuen einfacheren Drag-and-Drop-Modus hinzugefügt. Dieser Modus ersetzt auch den Drag-and-Drop-Modus
  für Flugpläne, deckt aber auch Markierungen und Benutzerpunkte ab. Aktiviere ihn im Menü `Karte` ->
  `Karte Drag-and-Drop-Bearbeitungsmodus` oder in der Symbolleiste. Dieser Modus ermöglicht das
  Verschieben von Flugplan-Wegpunkten, Flugplanabschnitten, den meisten Markierungen und allen
  Benutzerpunkten. Drag and Drop bedeutet jetzt: Halte die Maustaste gedrückt, während du ein Objekt
  bewegst, und lasse die Taste los, um es zu platzieren. Siehe auch Abschnitt
  `Markierungen und Benutzerpunkte` unten.
* Verbesserte Darstellung von Rollwegbeschriftungen. [#1290](https://github.com/albar965/littlenavmap/issues/1290)
* Schieberegler für maximale Landebahnlänge zum Dropdown-Menü im Flugplatz-Symbolleistenfilter
  hinzugefügt, um die Anzeige auf kleinere Flugplätze zu beschränken.
* Landebahnenden haben jetzt einen Hotspot, der es ermöglicht, die Enden ähnlich wie Parkpositionen
  als Startposition auszuwählen. Rechtsklicke auf den kleinen schwarz-weißen Kreis. Die Enden zeigen
  jetzt auch einen Tooltip mit Landebahninformationen.
* Für entfernungsbezogene Verfahrensabschnitte wird jetzt die DME-Position anstelle der LOC-Position
  verwendet. Danke an Justin [6639835](https://github.com/6639835) für die Änderung.
* Anzeige von Wegpunktnamen auf niedrigeren Zoomstufen hinzugefügt.
* Langer Name `Danger` wird jetzt für Lufträume verwendet, wo nötig.
  [#1312](https://github.com/albar965/littlenavmap/issues/1312)
* Darstellung von Regionen für den Touchscreen-Kartenmodus geändert und Kreuze entfernt. Option
  `Bildschirmbereichsmarkierungen` aus den Optionen auf der Seite `Kartenoptionen und Beschriftungen`
  entfernt.
* Die Anzahl der sichtbaren Punkte der Benutzerflugzeugspur wird jetzt auf 5000 zurückgesetzt. Du
  kannst den Wert auf der Optionsseite `Karte Flugzeugspur` bei Bedarf anpassen, beachte aber, dass
  größere Werte die Kartenbewegung ruckelig machen können.
* Kurvendarstellung behoben, wenn der vorherige Verfahrensabschnitt keine darstellbare Distanz hat,
  wie z. B. ein IF-Abschnitt mit Länge null, und der aktuelle Abschnitt einen expliziten
  Kurvenrichtungsindikator hat. Die Änderung ist auf Verfahrensabschnitte beschränkt, bei denen der
  vorherige Abschnitt keinen gültigen Anflugkurs für die Kurvenberechnung liefern kann. Danke an
  Justin [6639835](https://github.com/6639835) für die Änderung.
* VOR, NDB und Wegpunkte werden jetzt weiß gefüllt für bessere Sichtbarkeit. Dies ist standardmäßig
  aktiviert und kann in den Optionen auf der Seite `Kartenanzeige-Objekte` unter
  `Navigationshilfen, VOR, NDB, Wegpunkte und mehr` durch Abwählen von `Symbol füllen` deaktiviert
  werden.
* `Entf+Klick` oder `Ctrl+Alt+Shift+Klick` zum Löschen von Markierungen, Flugplan-Wegpunkten und
  Benutzerpunkten hinzugefügt. Siehe Kapitel `Markierungen und Benutzerpunkte` unten für Details.
* Karten-Overlay hinzugefügt, das Hilfe für Kartenaktionen anzeigt, um neuen Benutzern zu helfen. Du
  kannst es ausblenden, indem du mit der rechten Maustaste darauf klickst und `Ausblenden` aus dem
  Kontextmenü auswählst, oder es entsperren, um es auf der Karte zu verschieben. Aktiviere es wieder
  im Kartenkontextmenü im Untermenü `Karten-Overlays`.
* Konfigurationsoptionen für Karten-Overlays zum Menü `Werkzeuge` hinzugefügt.
* Menüs für Karten-Overlays vom Menü `Fenster` nach `Karte` und zum Kartenkontextmenü verschoben.
* Ein Kreuz-Mauszeiger zeigt jetzt verschiebbare Objekte an. Ein Zeigehand-Mauszeiger zeigt
  bearbeitbare oder entfernbare Objekte an. Dies hängt davon ab, ob `Karte Drag-and-Drop-Bearbeitungsmodus`
  aktiviert ist oder nicht. Siehe mehr unten im Abschnitt `Markierungen und Benutzerpunkte`.
* Bessere Anzeige von kurzen Messlinien über den Anti-Meridian. [#1381](https://github.com/albar965/littlenavmap/issues/1381)
* Weitere Verbesserungen der Kartenanzeige und Leistungsoptimierungen.

### Kartenthemen

* CARTO-Karten erfordern jetzt einen API-Schlüssel, der bei
  [CARTO API Key](https://carto.com/basemaps/apikey/) angefordert werden kann. Gib den Schlüssel im
  Feld `Carto API Key` in den Optionen auf der Seite `Kartenthema-Tasten` ein, um die drei
  CARTO-Karten `CARTO Dark Matter`, `CARTO Positron` und die neue `CARTO Voyager` zu verwenden.
  Beachte, dass alle enthaltenen CARTO-Karten denselben API-Schlüssel verwenden.
* Kostenlose Standard-Kartenthemen `OpenStreetMap German` und `OpenStreetMap French` hinzugefügt.
  Diese bieten eine bessere Anzeige von Namen durch die Verwendung lateinischer Synonyme in einigen
  Regionen der Welt und benötigen keinen API-Schlüssel oder ein Konto.
* Benutzerhinweis `(user)` zum Kartenthemenamen in Menüs hinzugefügt, um ein vom Benutzer
  installiertes Kartenthema anzuzeigen.
* Beschreibung für Kartenthemen einschließlich des Pfads wird jetzt in Tooltips im Menü und im
  Dropdown-Menü der Symbolleiste angezeigt.
* Maximale parallele Verbindungen für Kartenkachel-Downloads jetzt auf zwei begrenzt, um eine
  Serverüberlastung zu vermeiden. Dies verhindert, dass Little Navmap von Kartenanbietern wie
  OpenStreetMap oder OpenTopoMap blockiert wird.

### Höhenprofil

* Anzeigeoptionen für das Höhenprofil werden auf die Standardwerte zurückgesetzt. Rechtsklicke in das
  Profil und passe es nach Bedarf im Kontextmenü an. Weitere Einstellungen findest du in den Optionen
  auf den Seiten `Höhenprofil` und `Karte Flugplan`.
* Höhenanzeige für den Bereich um den Flugplan herum mit einer hellgrünen Farbe hinzugefügt. Dies
  zeigt die maximale Höhe innerhalb eines Pufferbereichs um den Plan. Der Pufferradius kann in den
  Optionen auf der Seite `Höhenprofil` geändert werden. Der dunkelgrüne Bereich zeigt wie bisher die
  Höhe unter dem Flugplan ohne Puffer.
* Separate Schriftarteinstellung für das Höhenprofil in den Optionen auf der Seite `Höhenprofil`
  hinzugefügt.
* Optimierungen zur Beschleunigung der Profilberechnung und erhöhte Profilgenauigkeit.

### Wetter

Siehe auch Abschnitt `Optionen` oben für zugehörige Einstellungen.

* X-Plane: Falsche UTC-Zeit- und Zeitzonenberechnung behoben, die zu falscher Zeit und falschem Datum
  im Fortschritts-Tab führte. [#1125](https://github.com/albar965/littlenavmap/issues/1125)
* METAR-Parser und Datumskorrektur behoben, die in einigen Fällen zu einem falschen Datum führen
  konnten.

### Suche

* Wiederherstellen der letzten Suchparameter in Flugplatz-, Navigationshilfe-, Verfahrens- und
  Benutzerpunktsuche jetzt auf Aus gestellt, um Verwirrung neuer Benutzer zu vermeiden. Aktiviere dies
  bei Bedarf wieder auf der Optionsseite `Start und Updates`.
* Dropdown-Listen hinzugefügt, die den Suchverlauf in den Kennungsfeldern der Flugplatz- und
  Navigationshilfesuche speichern. Klicke auf den Pfeil nach unten, um die Liste zu sehen. Rechtsklicke
  in das Sucheingabefeld, um den aktuellen Eintrag zu löschen oder den gesamten Verlauf aus dem
  Kontextmenü zu löschen. [#1335](https://github.com/albar965/littlenavmap/issues/1335)
* Vollständiger CSV-Export für alle Suchergebnistabellen hinzugefügt. Du kannst eine CSV-Datei aus dem
  Kontextmenü der Suchergebnistabelle im Untermenü `Mehr` speichern. `Suchergebnisse als CSV
  exportieren` exportiert den gesamten Datensatz nach der Filterung unter Verwendung aller Spalten
  unabhängig von der Auswahl der Spaltenreihenfolge. Die Funktion `Auswahl als CSV kopieren` hat sich
  nicht geändert und verwendet dieselbe Reihenfolge wie in der Ergebnistabelle, kopiert nur die
  Auswahl und lässt ausgeblendete Spalten weg.
* Defekte Tastenkürzel im Kennungsfeld der Navigationshilfesuche behoben. Drücken von `Return` im
  Eingabefeld öffnet das erste Ergebnis im Informationsfenster und zeigt es auf der Karte an. Drücken
  der Taste `Down` wechselt zur Ergebnisliste und wählt den ersten Eintrag aus.
* Das Muster `""` (zwei doppelte Anführungszeichen) kann jetzt verwendet werden, um nach leeren Feldern
  (`is null`) zu suchen, und `-` (Minus) kann verwendet werden, um nach nicht leeren Feldern
  (`is not null`) zu suchen.
* Weitere Korrekturen und Fehlerbehebungen für Aktualisierungsprobleme.

### Markierungen und Benutzerpunkte

Der Begriff Kartenmarkierungen (früher Benutzerobjekte oder Benutzermarkierungen) umfasst Messlinien,
Entfernungsringe, Verkehrsrunden, Warteschleifen und MSA-Diagramme. Dies sind alles Objekte, die vom
Benutzer erstellt, angepasst und auf der Karte platziert werden können. Du kannst Markierungen im
Hauptmenü `Markierungen` speichern, laden und löschen.

* Alle Bearbeitungs- und Löschaktionen für Markierungen und Benutzerpunkte in zwei
  Kartenkontextmenüpunkten `Objekt bearbeiten` und `Objekt löschen` zusammengefasst. Die
  Menüpunktbeschriftung wird an die zugehörigen Objekte angepasst.
* Alle Markierungen außer MSA-Diagrammen sind jetzt durch `Alt+Klick` oder über das Kartenkontextmenü
  bearbeitbar. `Entf+Klick` löscht Markierungen von der Karte.
  [#1168](https://github.com/albar965/littlenavmap/issues/1168)
* Farben können jetzt beim Erstellen oder Bearbeiten einer Markierung individuell festgelegt oder
  geändert werden.
* Das Verschieben von Benutzerpunkten verwendet jetzt die Cursor-Mitte als Hotspot anstelle des
  Symbols für eine einfachere Platzierung.
* Alle Markierungen wie Entfernungsringe oder Messlinien werden jetzt in einer XML-Textdatei
  `little_navmap.lnmmarker` im Einstellungsordner von Little Navmap gespeichert. Markierungen, die
  zuvor in `little_navmap.ini` gespeichert wurden, werden jetzt nach dem Update einmalig importiert
  und dann in die XML-Datei umgeleitet.
* Übergeordnetes Menü `Markierungen` hinzugefügt, mit dem alle Markierungen auf der Karte gelöscht,
  geladen, angehängt und gespeichert werden können. Ein Untermenü `Zuletzt verwendet` zeigt kürzlich
  verwendete Dateien.
* Du kannst jetzt die Markierung für das Zentrum der Entfernungssuche (gelbes Kreuz) in der Karte im
  Menü `Ansicht` -> `Markierungen` -> `Markierung für Zentrum der Entfernungssuche anzeigen`
  ausblenden. Sie wird wieder aktiviert, wenn du die Markierung platzierst.
* Die Zentralmarkierung für die Heimatansicht (Haus) kann in der Karte im Menü `Ansicht` ->
  `Markierungen` -> `Markierung für Heimatansicht anzeigen` ausgeblendet werden. Sie wird wieder
  aktiviert, wenn du die Heimatansicht zuweist.
* Ordner `Markierungen` zur Verzeichnisstruktur hinzugefügt. Verwende das Menü `Werkzeuge` ->
  `Verzeichnisstruktur erstellen`, um fehlende Ordner hinzuzufügen.

### Informationen

* Seiten `METAR & TAF` und `metar.cloud` zum Tab Flugplatinformationen hinzugefügt.
* Link `AirNav.com` aus der Liste der Flugplatzlinks entfernt, da die Daten nicht global sind.
* Mehrere Anzeige- und Formatierungsprobleme in Informationen und Karten-Tooltips korrigiert.

### Webserver

* QR-Code-Anzeige für die Webserver-Adresse in den Optionen auf der Seite `Webserver` und im Menü
  `Werkzeuge` hinzugefügt. Dies öffnet ein Dialogfenster, das einen QR-Code für den Computernamen
  oder die IP-Adresse anzeigt (wähle eines von beiden aus dem Dropdown-Listenfeld). Mach ein Foto mit
  einem Smartphone oder Tablet, um die Adresse zu öffnen.
* Defekte Windpfeile in der Flugplantabelle und mehr in der Weboberfläche beim Zugriff von macOS aus
  behoben. [#1318](https://github.com/albar965/littlenavmap/issues/1318)

### Szeneriebibliothek

* Das Länderfeld wird jetzt für alle Flugplätze basierend auf Daten von Drittanbietern (die enthaltene
  Zeitzonendatenbank) festgelegt, wenn die Szeneriebibliothek eines Simulators geladen wird. Beachte,
  dass alle Ländernamen auf Englisch aufgeführt sind. Jetzt werden auch alle falsch geschriebenen
  Ländernamen korrigiert. Dies wird beim Laden von Szeneriebibliotheksdaten aller Simulatoren
  angewendet.
* Luftstraßen ohne Namen werden jetzt übersprungen, um eine Ausnahme im SQL-Skript zu vermeiden.
  [#1386](https://github.com/albar965/littlenavmap/issues/1386)
* Problem bei der Berechnung von Luftstraßen mit mehrdeutigen Navigationshilfen für X-Plane und andere
  Simulatoren behoben. Beispiel: H84 begann fälschlicherweise bei IM/ZM bei ZMUB, während der richtige
  IM/ZM bei ZMKD ist. Beachte, dass dies nicht alle zugehörigen Probleme behebt.
  [#1332](https://github.com/albar965/littlenavmap/issues/1332)
* Flugplatzverfahrensanzeige korrigiert. Beispiel: Flugplatz XZ001I/ZSQD (XP12 ohne Navigraph) zeigte
  keine Verfahren an, da Qingdao Liuting fälschlicherweise erkannt wurde.
  [#1337](https://github.com/albar965/littlenavmap/issues/1337)
* Das Laden aller Navdata und aller Verfahren wird jetzt übersprungen, wenn ein Navigraph-Update in
  der Szeneriebibliothek von MSFS 2024 erkannt wird. Dies geschieht durch Prüfen auf Ordnernamen, die
  mit `navigraph-...` beginnen. Dies beschleunigt das Laden erheblich, wenn ein Update in MSFS 2024
  installiert ist, erfordert aber die zusätzliche Installation des Navigraph-Updates in Little
  Navmap.
* Navigationshilfe-Referenzdatei für MSFS 2024 aktualisiert.

### Allgemein

* Optimierungen zur Beschleunigung des Ladens von GLOBE-Höhendaten. Dateien werden jetzt im Speicher
  zwischengespeichert. Cache-Größe auf der Optionsseite `Erweitert` hinzugefügt. Auflösung und
  Genauigkeit bei der Höhenberechnung erhöht.
* Abstürze beim Melden von Verbindungsfehlern werden jetzt vermieden.
  [#1336](https://github.com/albar965/littlenavmap/issues/1336)
* Mehrere Probleme beim Neustart der Anwendung behoben.

### Befehlszeile

* Weitere Befehlszeilenfunktionen für Benutzerobjekte hinzugefügt. Option `--force` hinzugefügt, um
  Fragen zu `hat sich geändert` zu vermeiden. Sei vorsichtig mit dieser Option, da sie zu Datenverlust
  führen kann.
* Optionen zum Laden von GPX- und Markierungsdateien hinzugefügt. Starte das Programm mit der Option
  `-h` oder `--help` für weitere Informationen.

### Intern / Entwicklung

* Stilbehandlung geändert. `little_navmap_nightstyle.ini` in `little_navmap_darkstyle.ini` umbenannt.
  Stile `Fusion` und `Dunkel` werden jetzt aus in das Programm eingebetteten Ressourcen geladen. Du
  kannst die Stile weiterhin überschreiben, indem du eine Kopie der `.ini`-Dateien im
  Einstellungsordner ablegst.
* Optionen zum Laden von Rollwegpfaden von Landebahnen und zum Weglassen von Navigationshilfen für
  MSFS 2024 und 2020 hinzugefügt.
  NAVAIDS: Nur MSFS 2024 und MSFS 2020 - deaktiviert das vollständige Laden von Navigationshilfen.
           Überspringt Wegpunkte, VOR, NDB und ILS, um das Laden zu beschleunigen.
           Füge `NAVAIDS` zu `ExcludeBglObjectFilter` hinzu, um das Laden von Navigationshilfen zu
           überspringen.
  TAXIWAYRUNWAY: Nur MSFS 2024 und MSFS 2020 - schließt Rollwege vom Typ Landebahn aus oder ein.
                 Entferne `TAXIWAYRUNWAY` aus `ExcludeBglObjectFilter`, um diese einzubeziehen.
* Aufräumen in der Marble-Bibliothek. Der gesamte nicht benötigte Code, die Astro-Bibliothek, Plugins,
  QML, QtQuick und mehr entfernt.
* Probleme in Marble-Karten-Overlays behoben, bei denen Einstellungen nicht gespeichert wurden.
* Übersetzungen zu Marble hinzugefügt.
* Alles auf Qt 6.12.1 portiert.
* Auf Standard-C++20 aktualisiert, um die Kompilierung mit Qt 6.12 zu ermöglichen.
* Mindest-macOS ist jetzt 11. Intel- und Arm-Architekturen werden jetzt in ein Universal Binary
  kompiliert.
* Wayland-Bibliotheken für Linux hinzugefügt.
* Alle verwendeten Bibliotheken wie OpenSSL, Zip, SDKs und mehr auf den neuesten Stand aktualisiert.

**Siehe die enthaltene `CHANGELOG.txt` oder [hier](https://github.com/albar965/littlenavmap/blob/v3.2.5/CHANGELOG.txt) online für eine vollständige Liste über alle Versionen.**

**Alle Dateien werden von [VirusTotal](https://www.virustotal.com) geprüft.**

**Hinweis:** Es gibt immer ein oder zwei False Positives, während die Mehrheit von 60 bis 70 Antivirenprogrammen kein Problem sieht.
Es besteht kein Grund zur Besorgnis.
