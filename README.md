# 3D-Druck Kalkulator

**[App öffnen](https://newjoker93.github.io/3D-Druckkalkulation/)**

Ein kostenloser Preisrechner für 3D-gedruckte Teile. Du gibst Gewicht, Druckzeit und Stückzahl ein und erhältst sofort die Selbstkosten, den empfohlenen Verkaufspreis und deinen Gewinn pro Stück. Das Programm besteht aus **einer einzigen HTML-Datei**, läuft komplett im Browser und braucht weder Server noch Konto noch Installation.

![Der Kalkulator am PC: Verkaufspreis, Eingaben, Einstellungen und Kosten nebeneinander](bild-pc.jpg)

## Kurzanleitung in Bildern

### 1. Preis berechnen

![Gewicht, Druckzeit und Stückzahl eintippen, der Preis ändert sich sofort](bild-preis-berechnen.gif)

1. Unter **Verkauf → Kalkulator** Gewicht, Druckzeit und Stückzahl eintragen. Beides steht im Slicer, oder du lädst dort gleich die geslicte Datei.
2. Der Verkaufspreis oben rechnet bei jeder Eingabe mit.
3. Weiter unten siehst du alle Kosten pro Stück, deinen Gewinn und die Preise mit Mengenrabatt.

Filamentpreis, Strompreis, Stundenlohn und Marge trägst du einmal unter **Deine Einstellungen** ein. Sie bleiben gespeichert.

### 2. Auftrag anlegen

![Zwei Produkte in den Warenkorb legen und daraus einen Auftrag erstellen](bild-auftrag-anlegen.gif)

1. Jedes Produkt mit **In den Warenkorb** sammeln.
2. **Warenkorb** öffnen und **Auftrag erstellen** oder **Angebot erstellen** wählen.
3. Im Auftrag Kunde, Termin und Status ergänzen.

Für ein einzelnes Produkt geht es noch schneller mit **Als Auftrag übernehmen** oder **Als Angebot übernehmen**.

### 3. Rechnung drucken

![Rechnung mit Beispieldaten in der Druckvorschau](bild-rechnung.jpg)

1. Einmalig unter **Einstellungen** die Firmendaten eintragen.
2. Im Auftrag **Rechnung** antippen. Die Nummer wird automatisch vergeben.
3. Mit **Drucken** ausdrucken oder als PDF sichern.

### 4. Überblick behalten

![Startseite, Auswertung und Druckwarteschlange auf dem Handy](bild-uebersicht.jpg)

Die **Startseite** zeigt offene Aufträge und fällige Termine, die **Auswertung** Umsatz und Gewinn pro Monat und die **Druckwarteschlange**, wann welcher Druck voraussichtlich fertig ist.

### 5. Nachschlagen

![Materialtabelle und Fehlerdiagnose auf dem Handy](bild-wissen.jpg)

Unter **Wissen** stehen Temperaturen für 12 Filamente und Lösungen für typische Druckprobleme.

Alle Namen, Aufträge und Preise auf den Bildern sind Beispiele. Ausführliche Erklärungen zu jeder Funktion folgen weiter unten.

## Version

Aktuelle Version: **4.0.1** (25.12.2026)

Die Versionsnummer steht in der App unter Einstellungen → Über diese App.

### Änderungsverlauf

- **4.0.1** (25.12.2026): Menüleiste unten: der aktuelle Bereich ist immer richtig markiert, die Zahl der offenen Aufträge aktualisiert sich sofort; Seite „Drucker“: lange Bezeichnungen wie „Maschinenstundensatz“ laufen nicht mehr in das Nachbarfeld
- **4.0.0** (21.12.2026): Warenkorb im Kalkulator: mehrere Produkte sammeln und daraus ein Angebot oder einen Auftrag erstellen; Aufträge, Angebote, Auftragsbestätigungen und Rechnungen mit mehreren Positionen und Rabatt auf den ganzen Auftrag; bestehende Daten werden automatisch übernommen; Sets aus mehreren Teilen mit eigener Anzahl, Gewicht, Druckzeit und Material je Teil; Fotos in der Browser-Datenbank mit viel mehr Platz, Speicheranzeige unter Datensicherung; Menüleiste unten auf Handy und Tablet, Suche über Kunden, Aufträge, Angebote, Produkte, Materialien und Seiten; Wischen vom linken Rand zurück in der App auf dem Home-Bildschirm; Gewinnampel im Kalkulator mit besser lesbaren Farben
- **3.7.2** (20.12.2026): Bessere Lesbarkeit in allen Farbthemen: im weißen Design waren „Neue Kalkulation“ und die Knöpfe im Einrichtungsassistenten nicht lesbar; Kräftigere Farben der Preiskarte und Preisleiste in Violett, Blau, Grün, Sonnenuntergang, Rot und Rosa, damit die weiße Schrift gut lesbar ist; Dunklere Warnleiste und Erfolgsmeldung, besser lesbare Pfadzeile und Gebührenhinweis im weißen Design
- **3.7.1** (20.12.2026): Rote Meldung „Script error“ beim Teilen in Safari behoben: Fehler aus fremden Skripten (vom Browser oder von Erweiterungen) werden nicht mehr angezeigt
- **3.7.0** (20.12.2026): Als App auf dem Home-Bildschirm installierbar, mit eigenem App-Symbol und Offline-Nutzung; Einrichtungsassistent beim ersten Start, jederzeit unter Einstellungen erneut startbar, mit Import einer Sicherung; Verkaufskanäle (Direktverkauf, PayPal, Etsy, eBay, Kleinanzeigen, eigener Shop) mit hinterlegten Gebühren, Kanal im Auftrag und Auswertung je Kanal
- **3.6.0** (20.12.2026): Eigene Strich-Symbole statt Emojis in Menüleiste, Pfadzeile, Bereichskacheln, Überschriften, Schnellzugriffen und den Knöpfen der Preiskarte; Die Symbole nehmen die Farbe des gewählten Farbthemas an; Symbole aus Tabler Icons (MIT-Lizenz), direkt eingebaut und offline nutzbar
- **3.5.0** (19.12.2026): Schmalerer Kopfbereich auf allen Unterseiten, der große Titel steht nur noch auf der Startseite; Die Bereichsleiste bleibt beim Scrollen oben stehen; Mitlaufende Preisleiste im Kalkulator mit Preis und Gewinn pro Stück; Feine Linien statt Balken neben den Kartenüberschriften; Einstellungen im Kalkulator in fünf aufklappbare Gruppen mit Kurzübersicht aufgeteilt; Startseite: Titel „Übersicht“, Hinweis für den Einstieg, gleichmäßige Kacheln und Schnellzugriffe; Gleich breite Knöpfe „Als Auftrag/Angebot übernehmen“, Beträge mit gleich breiten Ziffern, flachere Eingabefelder auf dem Handy
- **3.4.2** (19.12.2026): Titel und Untertitel in der Handy-Ansicht mittig
- **3.4.1** (18.12.2026): Versionsnummer unter dem Titel entfernt (steht weiter unter Einstellungen → Über diese App); Drucker-Symbol neben dem Titel entfernt; Deutlichere Trennlinie zwischen Titel und Menüleiste
- **3.4.0** (18.12.2026): Bereich „Über diese App“ in den Einstellungen mit Versionsnummer, Änderungsverlauf und Anleitung (README); Versionsnummer unter dem Titel
- **3.3.0** (18.12.2026): Neue Fehlerleiste: rote Fehler und orange Warnungen fahren vom oberen Rand herein; Alle Fehlermeldungen laufen über die Leiste, auch bisher stille Fehler (Speicher voll, ungültiger Preis, leere Wartungsaufgabe)
- **3.2.0** (18.12.2026): Import liest 3MF-Dateien im ZIP64-Format von Bambu Studio; Klarere Beschriftung „Geslicte Datei laden“ und eigene Meldung für nicht geslicte Projektdateien
- **3.1.0** (18.12.2026): Import mit Plattenauswahl, Filamentfarben und -typ, automatischer Materialwahl; Vorschaubild aus der 3MF als Katalogfoto; Mehrere Dateien auf einmal als Produkte, Ziehen und Ablegen am PC
- **3.0.0** (18.12.2026): Neuer Aufbau mit Startseite und Bereichen Verkauf, Werkstatt, Wissen, Einstellungen; Kunden, Rechnungsübersicht, Produktkatalog mit Fotos; Wartungsplan, Druckwarteschlange, Fehlerdiagnose, Checkliste Gewerbe
- **2.7.0** (17.12.2026): Mehrere Drucker mit eigenen Profilen; Reiter Materialien mit Druck- und Trocknungswerten
- **2.6.0** (17.12.2026): Wahlweise fester Maschinenstundensatz; Menü in Gruppen; Korrektur: Datumsfeld überlappte in Aufträgen auf dem iPhone
- **2.5.0** (17.12.2026): Angebote mit Nummern, Auftragsbestätigung und Rechnung zum Drucken; Firmendaten für Dokumente
- **2.4.0** (16.12.2026): Bereiche Aufträge, Auswertung und Protokoll; Datensicherung zum Übertragen auf andere Geräte
- **2.3.0** (16.12.2026): Abschreibung (AfA) der Geräte
- **2.2.0** (16.12.2026): Produktliste, mehrere Filamente, Slicer-Import, Preisrundung; Korrekturen: blauer Balken auf dem iPhone, Felder auf gleicher Höhe, Preis blieb bei „–“ durch alte Speicherstände
- **2.1.0** (Dez. 2026): Währungsauswahl mit automatischer Umrechnung (EZB-Kurse); Titel wird mit übersetzt
- **2.0.0** (Dez. 2026): Acht Sprachen; Korrektur: Seite war auf dem iPhone zu breit
- **1.9.0** (Dez. 2026): Farbthemen Sonnenuntergang, Rot, Gold, Rosa; Gold als Standard; Neuer Titelbereich
- **1.8.0** (Dez. 2026): Ganze Bildschirmbreite am PC, Ergebnis als breite Leiste oben
- **1.7.0** (Dez. 2026): Mengenrabatt und Rüstzeit pro Auftrag
- **1.6.0** (Dez. 2026): Farbthemen Weiß und Schwarz
- **1.5.0** (Dez. 2026): Kostenbalken, Symbole, Gewinn-Ampel, erste Farbthemen, Mengenstaffel
- **1.4.0** (Dez. 2026): Mehrspaltiges Layout am PC
- **1.3.0** (Dez. 2026): Design im Stil des Wandpanels
- **1.2.0** (Dez. 2026): Versand, feste Plattformgebühr, Fixkosten
- **1.1.0** (Dez. 2026): Materialwahl mit passender Druckerleistung
- **1.0.0** (Dez. 2026): Erste Version: Kalkulation aus Strompreis, Laufzeit und Filament mit Gewinnmarge

## Funktionen

- Berechnung von Filament-, Strom- und Geräteverschleißkosten
- Maschinenkosten wahlweise einzeln (Strom, Verschleiß, AfA) oder als fester Maschinenstundensatz
- Abschreibung (AfA) der Geräte: Kaufpreis wird auf die Druckstunden der Nutzungsdauer verteilt
- Materialauswahl (PLA, PETG/TPU, ABS/ASA, PC/PA/CF), die die typische Druckerleistung voreinstellt
- Nachbearbeitung zum eigenen Stundenlohn, Rüstzeit pro Auftrag, Verpackung und Rücklage für Fehldrucke
- Versandkosten, prozentuale und feste Plattformgebühren, monatliche Fixkosten
- Wunschmarge als Prozentsatz vom Verkaufspreis
- Optionale Mehrwertsteuer (für Nicht-Kleinunternehmer)
- Kostenaufschlüsselung pro Stück mit Symbolen und einem farbigen Kostenbalken
- Gewinnanzeige mit Ampelfarben je nach Marge
- Mengenrabatt-Tabelle für 1, 5, 10 und 25 Stück
- Acht Sprachen (Deutsch, Englisch, Französisch, Niederländisch, Polnisch, Tschechisch, Dänisch, Italienisch) mit Auswahlfeld unter dem Titel, wählbarer Währung und automatischer Kursumrechnung; Zahlen und Euro-Beträge werden passend zur Sprache formatiert
- Produktliste: Teile unter einem Namen speichern und wieder laden
- Mehrere Filamente pro Teil für Mehrfarbdrucke
- Import von Gewicht und Druckzeit aus 3MF- und G-Code-Dateien des Slicers
- Preisrundung auf ,10 / ,50 / volle Beträge / x,90
- Startseite mit Kennzahlen, Hinweisen und Schnellzugriff
- Aufbau in Bereichen: Verkauf, Werkstatt, Wissen und Einstellungen, jeweils mit Unterseiten und Pfadzeile
- Kundenliste, Rechnungsübersicht mit Zahlungsstatus und Produktkatalog mit Fotos
- Wartungsplan mit Intervallen pro Drucker und Druckwarteschlange mit geschätzter Fertigstellung
- Fehlerdiagnose für 12 typische Druckprobleme und Checkliste für die Gewerbegründung
- Mehrere Drucker mit eigenen Profilen (Leistung, Verschleiß, Abschreibung, Maschinenstundensatz, Fehldruckquote)
- Materialübersicht mit Druck-, Bett- und Trocknungswerten für 12 Filamente
- Angebote, Auftragsbestätigungen und Rechnungen mit fortlaufender Nummer zum Drucken oder Speichern als PDF
- Auftragsverwaltung mit Kunde, Status, Termin und Notiz
- Auswertung mit Kennzahlen, Monatsdiagramm, Top-Produkten und Kleinunternehmergrenze
- Wartungs- und Druckprotokoll, das echten Verschleiß pro Stunde und echte Fehldruckquote ermittelt
- Datensicherung zum Übertragen aller Daten auf ein anderes Gerät
- Neun Farbthemen: Violett, Blau, Grün, edles Weiß, neutrales Dunkel, Sonnenuntergang, Rot, Gold und Rosa
- Eigene Einstellungen und Farbthema werden im Browser gespeichert
- Mobil und am PC nutzbar, auf breiten Bildschirmen mit mehreren Spalten nebeneinander

## Aufbau

Die App öffnet mit der **Startseite**. Die Leiste mit den Bereichen Start · Verkauf · Werkstatt · Wissen · Einstellungen sitzt auf Handy und Tablet unten am Bildschirm, wie bei einer App. Am Verkauf-Symbol zeigt eine Zahl die offenen Aufträge. Am PC steht die Leiste oben und bleibt beim Scrollen sichtbar. Auf den Unterseiten zeigt eine Pfadzeile (zum Beispiel „Start › Verkauf › Aufträge“), wo du bist, und führt zurück. Der große Titel steht nur auf der Startseite, auf allen anderen Seiten ist der Kopfbereich schmaler. Die Symbole in Menüleiste, Pfadzeile, Kacheln und Überschriften nehmen die Farbe des gewählten Farbthemas an.

| Bereich | Unterseiten |
|---|---|
| 🏠 Start | Kennzahlen, Hinweise, Schnellzugriff |
| 💶 Verkauf | Kalkulator, Angebote, Aufträge, Rechnungen, Kunden, Produktkatalog, Auswertung |
| 🛠️ Werkstatt | Drucker, Wartungsplan, Druckwarteschlange, Protokoll |
| 📚 Wissen | Materialien, Fehlerdiagnose, Checkliste Gewerbe |
| ⚙️ Einstellungen | Sprache, Währung, Farbthema, Firmendaten, Datensicherung |

Jede Seite hat eine eigene Adresse wie `…/#auftraege` oder `…/#wartung`, die du als Lesezeichen speichern kannst.

### Suche

Die Lupe oben rechts öffnet die Suche (am PC auch mit Strg+K oder der Taste /). Sie findet Kunden, Aufträge (auch über Positionen, Notizen und Rechnungsnummern), Angebote, Produkte, Materialien, Einträge der Fehlerdiagnose, Drucker und Seiten. Ein Tipp auf einen Treffer öffnet die passende Seite und hebt den Eintrag kurz hervor, die Eingabetaste öffnet den ersten Treffer.

### Wischen zum Zurückgehen

In der App auf dem Home-Bildschirm des iPhones wischst du vom linken Rand nach rechts, um eine Seite zurückzugehen, wie in anderen iPhone-Apps. In Safari und auf Android übernimmt das der Browser bzw. das System, deshalb ist die Geste dort nicht zusätzlich eingebaut.

## Startseite

Kennzahlen: offene Aufträge, fällige Termine der nächsten 7 Tage, Umsatz im laufenden Monat, offene Rechnungen und fällige Wartungen. Solange noch kein Auftrag und kein Angebot angelegt ist, steht dort stattdessen ein kurzer Hinweis, wie du anfängst. Darunter stehen Hinweise, jeweils mit Link: überfällige Rechnungen, überschrittene oder gefährdete Termine, fällige Wartungen, fehlende Firmendaten, Kleinunternehmergrenze ab 80 % und eine Erinnerung an die Datensicherung, wenn die letzte älter als 14 Tage ist.

## Kunden

Kunden mit Name, E-Mail, Telefon, Adresse und Notiz. „Kunden aus Aufträgen übernehmen“ legt alle Kundennamen aus Angeboten und Aufträgen als Kunden an. In Angeboten und Aufträgen füllt „Aus Kundenliste“ Name und Adresse aus. Pro Kunde siehst du Anzahl Aufträge, Angebote und Umsatz.

## Rechnungen

Alle Rechnungen aus den Aufträgen mit Nummer, Datum, Kunde, Betrag und Status: offen, überfällig (14 Tage nach Rechnungsdatum), bezahlt oder storniert. „Als bezahlt markieren“ setzt den Auftrag auf bezahlt. Oben stehen die Summen offen, überfällig und bezahlt im laufenden Jahr.

## Produktkatalog

Alle im Kalkulator gespeicherten Produkte mit Foto, Beschreibung, Preis für 1 Stück mit den aktuellen Einstellungen und Gewinn. Fotos werden auf 640 Pixel verkleinert und in der Browser-Datenbank (IndexedDB) gespeichert. Dort ist ein Vielfaches an Platz als im normalen Browser-Speicher, sodass auch viele Fotos kein „Speicher voll“ mehr auslösen. „Im Kalkulator öffnen“ lädt das Produkt in den Kalkulator.

## Wartungsplan

Pro Drucker legst du Aufgaben mit Intervall in Druckstunden an, oder übernimmst Beispielaufgaben (Bauplatte reinigen 50 h, Düse prüfen 200 h, Riemen prüfen 300 h, Achsen schmieren 500 h, Lüfter und Filter 500 h). Die Beispielintervalle sind grobe Richtwerte und sollten an die Angaben des Herstellers angepasst werden. Ein Balken zeigt, wie viel vom Intervall verbraucht ist (grün, ab 80 % orange „bald fällig“, ab 100 % rot „fällig“). „Erledigt“ setzt den Zähler zurück und trägt die Wartung ins Protokoll ein. Druckstunden kommen aus Aufträgen und Fehldrucken oder aus der Angabe „Druckstunden gesamt laut Drucker“.

## Druckwarteschlange

Alle Aufträge mit Status angefragt oder in Druck, getrennt nach Drucker. Laufende Drucke stehen oben, danach nach Termin sortiert. Die Fertigstellung wird geschätzt, als würde ab jetzt ohne Pause nacheinander gedruckt. Liegt sie nach dem Termin, erscheint „Termin gefährdet“. Den Status änderst du direkt in der Liste.

## Fehlerdiagnose und Checkliste

Die **Fehlerdiagnose** beschreibt 12 typische Probleme (Verzug, Haftung, Fäden, Unterextrusion, verstopfte Düse, Schichtverschiebung, Elefantenfuß, Schichttrennung, feuchtes Filament, Überhänge, Naht, Ghosting) mit Ursachen und Lösungen und lässt sich durchsuchen.

Die **Checkliste Gewerbe** enthält 13 Punkte von der Gewerbeanmeldung bis zum E-Rechnungs-Empfang zum Abhaken (gespeichert unter `druckkalk-check`). Sie ist ohne Gewähr und ersetzt keine Rechts- oder Steuerberatung.

Die längeren Texte dieser Seiten gibt es auf Deutsch und Englisch, in den übrigen Sprachen erscheinen sie auf Englisch.

## Benutzung

1. Datei `index.html` im Browser öffnen (Doppelklick genügt, oder über GitHub Pages).
2. Unter **Deine Einstellungen** Filamentpreis, Strompreis, Material/Leistung, Stundenlohn und weitere Kosten eintragen.
3. Unter **Das Teil** Gewicht, Support-/Purge-Abfall, Druckzeit, Stückzahl und Nachbearbeitungszeit eingeben.
4. Den Verkaufspreis oben, die Aufschlüsselung unter **Kosten pro Stück** und die Rabattpreise unter **Mengenrabatt** ablesen.
5. Oben rechts über die Farbpunkte das gewünschte Farbthema wählen.

Beim allerersten Öffnen führt ein **Einrichtungsassistent** in fünf kurzen Schritten durch Sprache und Währung, Drucker und Material, Verkaufskanal, Stundenlohn und Marge sowie die Firmendaten. Jeder Schritt lässt sich überspringen, und alles kann später geändert werden. Über **Einstellungen → Einrichtungsassistent starten** öffnest du ihn jederzeit wieder. Auf der ersten Seite kannst du stattdessen auch direkt eine Sicherung importieren.

## Als App auf dem Home-Bildschirm

Der Kalkulator lässt sich wie eine richtige App installieren, mit eigenem Symbol, ohne Browserleisten und auch ohne Internet nutzbar:

- **iPhone/iPad:** Die Seite in Safari öffnen, auf „Teilen“ tippen und „Zum Home-Bildschirm“ wählen.
- **Android:** Die Seite in Chrome öffnen, im Menü ⋮ auf „App installieren“ oder „Zum Startbildschirm hinzufügen“ tippen.
- **PC:** In Chrome oder Edge erscheint in der Adressleiste ein Symbol zum Installieren.

Wichtig für das iPhone: Die App auf dem Home-Bildschirm hat einen eigenen Speicher und sieht die Daten aus Safari nicht. Wenn du den Kalkulator vorher in Safari benutzt hast, lade dort unter **Einstellungen → Datensicherung** die Sicherung herunter und importiere sie in der App auf der ersten Seite des Einrichtungsassistenten (oder unter Einstellungen → Datensicherung).

Online lädt die App immer die neueste Version von GitHub, offline die zuletzt gespeicherte. Die Wechselkurse brauchen eine Internetverbindung, sonst werden die zuletzt geladenen Kurse verwendet.

## Eingabefelder

### Das Teil

| Feld | Bedeutung |
|---|---|
| Gewicht Teil (g) | Filamentgewicht des fertigen Teils laut Slicer |
| Support/Purge-Abfall (g) | Zusätzliches Material für Stützen, Reinigungsblöcke und Farbwechsel |
| Druckzeit Stunden / Minuten | Dauer eines Druckvorgangs laut Slicer |
| Stückzahl | Anzahl der Teile in der Bestellung |
| Nachbearbeitung (Min.) | Arbeitszeit pro Stück (Stützen entfernen, Schleifen, Verpacken) |

#### Sets aus mehreren Teilen

Besteht ein Produkt aus mehreren Druckteilen (zum Beispiel Figur und Sockel), setzt du oben im Feld „Das Teil“ das Häkchen **Set aus mehreren Teilen**. Für jedes Teil trägst du Bezeichnung, Anzahl pro Set, Gewicht, Druckzeit und Material ein. Gewicht und Druckzeit werden automatisch zusammengezählt (die Felder darunter sind dann gesperrt), der Strom wird je Teil mit der Leistung seines Materials berechnet. „Wie Drucker-Einstellung“ nimmt die eingestellte Druckerleistung. Die Stückzahl zählt dann ganze Sets. In Aufträgen, Angeboten und auf Rechnungen steht unter dem Produktnamen, woraus das Set besteht (zum Beispiel „1× Figur, 2× Sockel“). Gespeicherte Produkte merken sich ihre Teile. Beim Laden einer Slicer-Datei wird das Set ausgeschaltet.

### Deine Einstellungen

Die Einstellungen sind in fünf Gruppen aufgeteilt, die du auf- und zuklappen kannst: Drucker & Material, Maschinenkosten & Abschreibung, Arbeit & Aufschläge, Verkauf & Versand sowie Mengenrabatt & Rüstzeit. Im zugeklappten Zustand zeigt jede Gruppe die wichtigsten Werte in einer Zeile. Welche Gruppen offen sind, merkt sich die App.

| Feld | Bedeutung | Startwert |
|---|---|---|
| Verkaufskanal | Trägt die Gebühren der Plattform automatisch ein (siehe unten) | Ohne Angabe |
| Filament (€/kg) | Einkaufspreis pro Kilogramm | 20 |
| Strom (€/kWh) | Dein Strompreis | 0,35 |
| Material | Setzt die Leistung automatisch | PLA |
| Ø Leistung Drucker (W) | Durchschnittliche Leistungsaufnahme beim Drucken | 240 |
| Verschleiß Drucker (€/h) | Verschleißteile und Wartung (Düsen, Platten, Riemen) | 0,30 |
| Anschaffungskosten Geräte (€, netto) | Kaufpreis von Drucker und Zubehör für die Abschreibung | 0 |
| Nutzungsdauer (Jahre) | Zeitraum, über den die Geräte abgeschrieben werden | 3 |
| Druckstunden pro Jahr | Erwartete Druckstunden pro Jahr | 1500 |
| Stundenlohn (€/h) | Bewertung deiner Arbeitszeit | 15 |
| Verpackung/Sonstiges (€) | Material pro Stück | 0,50 |
| Fehldruckquote (%) | Aufschlag für misslungene Drucke | 10 |
| Gewinnmarge (% vom Preis) | Gewünschter Gewinnanteil am Verkaufspreis | 30 |
| Plattformgebühr (%) | Prozentuale Gebühr (z. B. Etsy, eBay) | 0 |
| MwSt. (%) | Steuersatz, wirkt nur bei aktivierter Option | 19 |
| Versand pro Bestellung (€, brutto) | Versandkosten pro Bestellung | 4,99 |
| Feste Plattformgebühr pro Bestellung (€) | Feste Gebühr je Bestellung | 0 |
| Fixkosten pro Monat (€) | Software, Versicherung und Ähnliches | 0 |
| Verkaufte Teile pro Monat | Verteilt die Fixkosten auf die Teile | 50 |
| Rabatt ab 5 / 10 / 25 Stück (%) | Mengenrabatt für die Rabatt-Tabelle | 5 / 10 / 15 |
| Rüstzeit pro Auftrag (Min.) | Aufwand je Bestellung (Platte vorbereiten, Datei laden), wird auf die Stückzahl verteilt | 10 |

Zwei Schalter steuern außerdem:

- **MwSt. aufschlagen:** schlägt die MwSt. auf den Preis auf. Für Kleinunternehmer ausgeschaltet lassen.
- **Versand dem Kunden berechnen:** Ist er aktiv, wird der Versand zusätzlich zum Teilepreis ausgewiesen. Ist er aus, trägst du den Versand selbst, und er fließt anteilig in die Selbstkosten ein.

Die Startwerte sind Beispielwerte. Bitte passe sie an dein Gerät, dein Material und deine tatsächlichen Kosten an.

### Verkaufskanäle

In der Gruppe **Verkauf & Versand** wählst du, wo du verkaufst. Die App trägt dann die prozentuale und die feste Gebühr pro Bestellung ein. Änderst du die Werte, merkt sich die App deine Werte für diesen Kanal. Stand der Vorlagen: Dezember 2026.

| Kanal | Gebühr | Zusammensetzung |
|---|---|---|
| Direktverkauf | 0 % | Bar oder Überweisung |
| Direkt mit PayPal | 2,49 % + 0,35 € | PayPal „Waren und Dienstleistungen“ |
| Etsy | 10,5 % + 0,48 € | 6,5 % Transaktionsgebühr + 4 % + 0,30 € Zahlungsabwicklung + 0,20 USD Einstellgebühr; ohne Offsite Ads |
| eBay (gewerblich) | 14 % + 0,45 € | z. B. Möbel & Wohnen oder Bastelbedarf, je nach Kategorie anders; 0,35 € bei Bestellungen bis 10 € |
| Kleinanzeigen | 0 % | Die Gebühr von „Sicher bezahlen“ zahlt der Käufer |
| Eigener Shop | 0 % | Gebühren deines Zahlungsanbieters selbst eintragen |

Plattformen ändern ihre Gebühren regelmäßig. Prüfe die Werte deshalb ab und zu auf der Seite der jeweiligen Plattform.

## Maschinenkosten

Unter „Maschinenkosten“ wählst du, wie die Kosten des Druckers in den Preis eingehen:

- **Einzeln berechnen (Standard):** Strom, Verschleiß und Abschreibung werden getrennt aus den jeweiligen Feldern berechnet. Darunter zeigt der Kalkulator, welchem Maschinenstundensatz das entspricht.
- **Fester Maschinenstundensatz:** Du trägst einen Betrag pro Druckstunde ein, zum Beispiel aus deiner eigenen Kalkulation. Er ersetzt Strom, Verschleiß und Abschreibung; die Felder dafür werden ausgeblendet. In der Kostenliste erscheint eine Zeile „Maschinenkosten“.

```
Maschinenkosten = Druckzeit(h) × Maschinenstundensatz(€/h)
```

## Abschreibung (AfA)

Die Abschreibung verteilt den Kaufpreis deiner Geräte gleichmäßig auf alle Druckstunden der Nutzungsdauer (lineare, kalkulatorische Abschreibung). Beispiel: 1.500 € Kaufpreis, 3 Jahre, 1.500 Druckstunden pro Jahr ergeben 0,33 € pro Druckstunde. Ein Druck mit 3 Stunden trägt also 1,00 € Abschreibung. Mit 0 € Anschaffungskosten ist die Abschreibung ausgeschaltet.

Wenn du die Abschreibung nutzt, sollte das Feld „Verschleiß Drucker" nur noch Verschleißteile und Wartung enthalten, sonst wird der Kaufpreis doppelt gerechnet. Die Rechnung dient der Preiskalkulation. Wie du die Geräte steuerlich absetzt (zum Beispiel sofort als geringwertiges Wirtschaftsgut bis 800 € netto, linear über die Nutzungsdauer oder degressiv), ist davon unabhängig und gehört in die Buchhaltung. Bitte mit Steuerberater klären.

## Materialwerte

| Material | Leistung | Quelle |
|---|---|---|
| PLA | 240 W | Herstellerangabe Bambu Lab H3C (Dauerleistung) |
| PETG/TPU | ca. 300 W | Schätzung |
| ABS/ASA | ca. 450 W | Schätzung |
| PC/PA/CF | 540 W | Herstellerangabe Bambu Lab H3C (Dauerleistung) |
| Eigener Wert | frei | z. B. mit einer Steckdose mit Strommessung ermittelt |

Die Werte sind Durchschnittswerte für den laufenden Druck. Aufheizen, Raumtemperatur und Druckprofil beeinflussen den echten Verbrauch. Ändert man die Wattzahl von Hand, springt die Auswahl auf „Eigener Wert".

## Berechnung

```
Material           = (Gewicht + Abfall) / 1000 × Filamentpreis
Strom              = Druckzeit(h) × Leistung(W) / 1000 × Strompreis
Verschleiß         = Druckzeit(h) × Verschleiß(€/h)
Abschreibung (AfA) = Druckzeit(h) × Anschaffungskosten / (Nutzungsdauer × Druckstunden pro Jahr)
Arbeit             = Nachbearbeitung(min) / 60 × Stundenlohn
Basiskosten        = Material + Strom + Verschleiß + Abschreibung + Arbeit + Verpackung
Fehldruck-Rücklage = Basiskosten × Fehldruckquote
Fixkostenanteil    = Fixkosten pro Monat / Verkaufte Teile pro Monat
Versandanteil      = Versand / Stückzahl          (nur wenn du den Versand trägst)
Rüstzeit-Anteil    = Rüstzeit(min) / 60 × Stundenlohn / Stückzahl

Selbstkosten       = Basiskosten + Fehldruck-Rücklage + Fixkostenanteil
                     + Versandanteil + Rüstzeit-Anteil
Feste Gebühr/Stück = Feste Plattformgebühr / Stückzahl

Netto-Preis        = (Selbstkosten + Feste Gebühr/Stück) / (1 − Marge − Plattformgebühr%)
Plattformgebühr    = Netto-Preis × Plattformgebühr% + Feste Gebühr/Stück
Gewinn             = Netto-Preis − Plattformgebühr − Selbstkosten
Verkaufspreis      = Netto-Preis                    (mit MwSt.: Netto-Preis × (1 + MwSt.))
```

Marge und prozentuale Plattformgebühr beziehen sich auf den Verkaufspreis, nicht auf die Selbstkosten. Ergeben beide zusammen 100 % oder mehr, zeigt der Kalkulator „Marge zu hoch". Der Versand, den du dem Kunden berechnest, wird nicht mit MwSt. aufgeschlagen, gib ihn deshalb brutto ein.

### Beispiel mit den Startwerten

Ein Teil mit 50 g, 10 g Abfall und 3 Stunden Druckzeit, 1 Stück:

- Filament 1,20 €, Strom 0,25 €, Verschleiß 0,90 €, Nachbearbeitung 2,50 €, Verpackung 0,50 € ergeben 5,35 € Basiskosten
- plus 10 % Fehldruck-Rücklage (0,54 €) und Rüstzeit-Anteil (2,50 €) ergeben rund 8,39 € Selbstkosten
- bei 30 % Marge ergibt das einen Verkaufspreis von rund 11,98 € und einen Gewinn von rund 3,59 €

### Mengenrabatt

Die Tabelle berechnet für 1, 5, 10 und 25 Stück neu, wie sich Versand-, Rüstzeit- und feste Gebührenanteile auf die Menge verteilen. Auf den Netto-Preis wird dann der eingestellte Rabatt angewendet. Der Gewinn pro Stück ist der rabattierte Preis abzüglich Plattformgebühr und Selbstkosten, so siehst du, wie weit du mit dem Rabatt heruntergehen kannst. Wird die MwSt. aufgeschlagen, zeigt die Tabelle den Preis inklusive MwSt., der Gewinn bleibt netto.

## Gewinnanzeige und Kostenbalken

Die Zeile **Gewinn** in der Kostenliste ändert ihre Farbe nach der tatsächlichen Marge (Gewinn geteilt durch Netto-Preis):

| Marge | Farbe |
|---|---|
| ab 25 % | grün |
| ab 10 % | orange |
| darunter | rot |

Im Thema „Dunkel" ist die Zeile bewusst grau. Der Kostenbalken zeigt den Anteil von Filament (orange), Strom (gelb), Arbeit und Geräte (blau) sowie Sonstiges (pink) an den Selbstkosten.

## Sprachen

Unter dem Titel wählst du links die Sprache und rechts daneben die Währung (EUR, USD, GBP, CHF, PLN, CZK, DKK, SEK, NOK). Beim Wechsel der Währung werden alle Geldbeträge in den Feldern (Filament, Strom, Verschleiß, Stundenlohn, Verpackung, Versand, feste Gebühr, Fixkosten) automatisch umgerechnet, ebenso die Anzeige der Preise und die Einheiten in den Feldbeschriftungen. Intern bleiben deine Werte in Euro gespeichert, damit beim Hin- und Herschalten nichts durch Rundung abdriftet. Wenn du in einer anderen Währung Werte eintippst, werden sie mit dem aktuellen Kurs nach Euro zurückgerechnet. Die Währung wird unter `druckkalk-cur` gespeichert.

### Wechselkurse

Die Kurse kommen von der kostenlosen Frankfurter-API (`api.frankfurter.dev`, Referenzkurse der Europäischen Zentralbank) und werden beim Öffnen abgerufen. Sie werden 12 Stunden im Browser zwischengespeichert (`druckkalk-rates`). Unter der Auswahl steht der verwendete Kurs mit Datum.

Kann die Seite die Kurse nicht abrufen (offline, Dienst nicht erreichbar oder die Seite läuft in einer Umgebung, die Anfragen an fremde Server sperrt), nutzt der Kalkulator den zuletzt gespeicherten Kurs. Gibt es keinen, rechnet er mit festen Richtwerten und zeigt den Hinweis „Richtwert, nicht live" an. Diese Richtwerte stehen im Objekt `RATES` in der Datei und sollten gelegentlich aktualisiert werden. Die Kurse sind Referenzkurse und keine Handelskurse, für Zahlungen gelten die Kurse deiner Bank oder Plattform. Beim ersten Öffnen nimmt der Kalkulator die Sprache deines Browsers, wenn sie unterstützt wird (sonst Englisch). Die Wahl wird im Browser gespeichert (`druckkalk-lang`). Die Übersetzungen stehen direkt in der Datei im Objekt `T`, jede Sprache ist eine Liste in derselben Reihenfolge wie die deutschen Texte in `DEK`. Eine weitere Sprache fügst du hinzu, indem du eine Liste ergänzt und eine Option im Auswahlfeld anlegst.

## Farbthemen

![Die neun Farbthemen: Schwarz, Weiß, Violett, Blau, Grün, Sonnenuntergang, Rot, Gold und Rosa](bild-farbthemen.jpg)

In einer eigenen Zeile unter Sprache und Währung wählst du zwischen Schwarz, Weiß, Violett, Blau, Grün, Sonnenuntergang, Rot, Gold und Rosa. Beim ersten Öffnen ist Gold voreingestellt. Die Wahl wird im Browser gespeichert.

Alle Farbthemen sind auf Lesbarkeit geprüft: Texte erreichen mindestens ein Kontrastverhältnis von 4,5:1 zum Hintergrund, Symbole mindestens 3:1 (Richtwerte der WCAG). Geprüft werden alle Seiten, der Einrichtungsassistent, die Fehlerleiste, die mitlaufenden Leisten und die Dokumentvorschau.

## Layout

Das Layout passt sich der Fensterbreite an: eine Spalte auf dem Handy und zwei Spalten ab etwa 700 Pixel. Ab etwa 1000 Pixel Fensterbreite steht oben eine breite Ergebnisleiste mit Verkaufspreis und Gewinn über die ganze Breite, darunter drei Spalten: Das Teil, Deine Einstellungen sowie Kosten pro Stück mit Mengenrabatt. Wenn du im Kalkulator nach unten scrollst, erscheint unten eine Leiste mit dem aktuellen Preis und Gewinn pro Stück. Ein Tipp darauf bringt dich zurück nach oben.

## Angebote

Im Kalkulator legt „Als Angebot übernehmen“ die aktuelle Berechnung als Angebot an. Es bekommt eine fortlaufende Nummer (A-Jahr-001) und ist 14 Tage gültig. Im Bereich **Angebote** trägst du Kunde, Adresse und Notiz ein, änderst das Gültigkeitsdatum und den Status (offen, angenommen, abgelehnt). „In Auftrag umwandeln“ übernimmt das Angebot als Auftrag mit Status „in Druck“.

Unter **Einstellungen** stehen deine **Firmendaten** (Name, Anschrift, E-Mail/Telefon, Steuernummer oder USt-IdNr., Bankverbindung). Sie erscheinen auf allen Dokumenten.

## Dokumente drucken

Für Angebote gibt es ein Angebot, für Aufträge eine Auftragsbestätigung und eine Rechnung. Die Dokumente öffnen sich als Vorschau auf weißem Papier; „Drucken“ öffnet den Druckdialog, dort kannst du auch „Als PDF sichern“ wählen. In der Vorschau bei Claude ist Drucken gesperrt, auf GitHub Pages funktioniert es.

- **Rechnungsnummer:** Beim ersten Öffnen der Rechnung wird eine fortlaufende Nummer (R-Jahr-001) mit Rechnungsdatum vergeben und am Auftrag gespeichert. Weitere Aufrufe zeigen dieselbe Rechnung.
- **Umsatzsteuer:** Wurde der Auftrag mit aktivierter MwSt. berechnet, zeigt die Rechnung Nettobeträge, Steuersatz, Steuerbetrag und Gesamtbetrag. Sonst erscheint der Hinweis „Gemäß § 19 UStG wird keine Umsatzsteuer berechnet.“
- **Pflichtangaben:** Fehlen Name, Anschrift, Steuernummer oder Kundendaten, zeigt die Vorschau einen roten Hinweis (wird nicht mitgedruckt).
- **E-Rechnung:** Kleinunternehmer nach § 19 UStG und Rechnungen an Privatkunden brauchen keine E-Rechnung. Wer umsatzsteuerpflichtig ist und an andere Unternehmen in Deutschland verkauft, muss je nach Größe ab 2027, spätestens ab 2028 E-Rechnungen ausstellen. Das kann dieses Programm nicht; dafür ist eine Rechnungssoftware nötig.

Die Vorlage ersetzt keine Steuerberatung.

## Import aus Bambu Studio und anderen Slicern

Im Kalkulator unter „Das Teil“ lädst du eine oder mehrere Slicer-Dateien. Auf dem PC kannst du die Dateien auch einfach auf die Karte ziehen.

- **Geslicte 3MF (`.gcode.3mf`):** liest pro Druckplatte Druckzeit, Filamentgewicht, Filamenttyp und Farbe aus `Metadata/slice_info.config` sowie das Vorschaubild `Metadata/plate_N.png`. Bei mehreren Platten wählst du eine Platte oder „Alle Platten“.
- **G-Code (`.gcode`):** liest Druckzeit, Gewicht pro Filament sowie Typ und Farbe aus dem Kopf- und Konfigurationsblock (Bambu Studio, OrcaSlicer, PrusaSlicer und ähnliche).
- **ZIP64:** Bambu Studio speichert 3MF-Dateien im ZIP64-Format; der Import liest normales ZIP und ZIP64.
- **Nicht geslicte 3MF:** enthält keine Druckdaten. Die App zeigt dann einen Hinweis, die Platte in Bambu Studio zu slicen und als geslicte Datei zu exportieren.

Beim Import mit einer Datei werden Gewicht (schwerstes Filament als Hauptfilament), weitere Filamente mit Farbpunkt, Druckzeit und Produktname (aus dem Dateinamen) eingetragen. Das Material wird anhand des Filamenttyps gesetzt (PLA, PETG/TPU, ABS/ASA, PC/PA), außer du nutzt „Eigener Wert“ für die Leistung. Speicherst du das Teil danach als Produkt, wird das Vorschaubild als Katalogfoto übernommen.

Mit mehreren Dateien auf einmal legt die App direkt je Datei ein Produkt an (alle Platten zusammengerechnet, mit Vorschaubild), ohne den Kalkulator zu verändern.

Das Slicer-Gewicht enthält in der Regel schon Stützen und Spülmaterial. Prüfe deshalb das Feld „Support/Purge-Abfall“, damit nichts doppelt gerechnet wird.

Eine direkte Verbindung zum Drucker oder zu Bambu Studio ist nicht möglich: Bambu Lab lässt Fremdsoftware nur über Bambu Connect oder im Entwicklermodus (nur LAN) zu, und eine Webseite kann keine direkte MQTT-Verbindung zum Drucker aufbauen.

## Aufträge

Im Kalkulator legt der Knopf „Als Auftrag übernehmen“ die aktuelle Berechnung als Auftrag an: Produktname (aus dem Feld „Produktname“ der Produktliste, sonst „Auftrag n“), Menge, Preis pro Stück, Gesamtpreis, Versand, Gewinn, Materialverbrauch und Druckzeit werden dabei festgehalten. Spätere Änderungen im Kalkulator ändern bestehende Aufträge nicht. Der gewählte Verkaufskanal wird mitgespeichert und lässt sich im Auftrag ändern.

Im Bereich **Aufträge** trägst du Kunde, Termin und Notiz ein und setzt den Status: angefragt, in Druck, versendet, bezahlt oder storniert. Die Farbe am linken Rand zeigt den Status. Oben filterst du nach Status, „Offen“ zeigt angefragte und laufende Aufträge. Die Zahl im Menü zeigt die offenen Aufträge. Löschen geht mit zweimaligem Tippen.

## Warenkorb und Aufträge mit mehreren Positionen

Mit **In den Warenkorb** im Kalkulator legst du die aktuelle Berechnung als Position ab. Der Name kommt aus dem Feld „Produktname“, sonst heißt die Position „Position 1“, „Position 2“ usw. Danach kannst du das nächste Produkt kalkulieren und ebenfalls hinzufügen. Der Knopf **Warenkorb** zeigt die Anzahl der Positionen und öffnet die Übersicht mit Zwischensumme, Versand, Gesamtbetrag und Gewinn. Dort benennst du Positionen um, entfernst sie und machst mit einem Tipp ein **Angebot** oder einen **Auftrag** daraus. Der Warenkorb bleibt gespeichert, bis du daraus etwas erstellst oder ihn leerst.

Versand wird pro Auftrag nur einmal berechnet. Die feste Plattformgebühr und nicht weiterberechnete Versandkosten, die in jeder einzelnen Kalkulation stecken, werden ab der zweiten Position beim Gewinn wieder herausgerechnet, damit sie nicht doppelt zählen.

In Aufträgen und Angeboten mit mehreren Positionen stehen die Positionen mit Menge, Einzelpreis und Summe, einzelne Positionen lassen sich entfernen. Jeder Auftrag und jedes Angebot hat außerdem das Feld **Rabatt auf den ganzen Auftrag** in Prozent. Der Rabatt mindert Umsatz und Gewinn und erscheint auf Angebot, Auftragsbestätigung und Rechnung als eigene Zeile. Bestehende Aufträge und Angebote aus früheren Versionen werden automatisch als Aufträge mit einer Position übernommen.

## Auswertung

Gezählt werden nur Aufträge mit Status in Druck, versendet oder bezahlt, jeweils ohne MwSt. Der Umsatz enthält den Versand, der dem Kunden berechnet wird.

- **Kennzahlen** für das gewählte Jahr: Umsatz, Gewinn, Aufträge, Druckstunden, durchschnittliche Marge und offene Aufträge
- **Monatsdiagramm** mit Umsatz (blau) und Gewinn (grün); ein Tipp auf einen Monat zeigt die Werte
- **Top-Produkte** nach Umsatz, bei Aufträgen mit mehreren Positionen je Position gezählt
- **Verkaufskanäle**: Umsatz, Gewinn und Marge je Kanal, sortiert nach Gewinn
- **Kleinunternehmergrenze**: Umsatz des laufenden Kalenderjahres im Verhältnis zur Grenze von 25.000 € (für das Folgejahr) und 100.000 € (im laufenden Jahr). Die Anzeige ist nur ein Richtwert und keine Steuerberatung.

## Protokoll

Hier trägst du **Ersatzteile**, **Wartungen** und **Fehldrucke** ein, jeweils mit Datum, Beschreibung, Kosten, verlorener Druckzeit und verlorenem Material.

Daraus ermittelt die App:

```
Verschleiß pro Druckstunde = Kosten aller Ersatzteile und Wartungen / Druckstunden
Fehldruckquote             = verlorene Druckzeit der Fehldrucke / Druckstunden × 100
```

Als Druckstunden zählen die Aufträge mit Status in Druck, versendet oder bezahlt plus die verlorene Zeit der Fehldrucke. Alternativ trägst du die Gesamtstunden laut Drucker ein. Die Werte erscheinen erst ab 20 Druckstunden. Mit „In Kalkulator übernehmen“ ersetzt du die Platzhalter im Kalkulator durch deine gemessenen Werte.

## Drucker

Jeder Drucker hat ein eigenes Profil mit Material/Leistung, Verschleiß, Abschreibung, Maschinenkosten-Modus, Maschinenstundensatz und Fehldruckquote. Oben in „Deine Einstellungen“ wählst du den aktiven Drucker; die Felder darunter zeigen und speichern dessen Werte. Strompreis, Filamentpreis, Stundenlohn und alle übrigen Einstellungen gelten für alle Drucker.

Im Bereich **Drucker** legst du weitere Drucker an (sie übernehmen die Werte des aktiven Druckers), benennst sie um, machst einen Drucker aktiv oder löschst ihn. Pro Drucker siehst du Druckstunden, Aufträge, Wartungskosten, Maschinenstundensatz, Leistung und gemessenen Verschleiß.

Aufträge und Angebote merken sich den Drucker, mit dem sie berechnet wurden. Neue Protokolleinträge gehören zum aktiven Drucker, und die gemessenen Werte im Protokoll gelten für den aktiven Drucker. Die Auswertung zeigt die Druckstunden pro Drucker. Bestehende Daten aus älteren Versionen werden beim ersten Start dem „Drucker 1“ zugeordnet.

## Materialien

Der Bereich **Materialien** ist ein Nachschlagewerk für PLA, PLA-CF, PETG, PETG-CF, TPU, ABS, ASA, PC, PA (Nylon), PA-CF/GF, PET-CF/GF und PVA. Eine Vergleichstabelle zeigt Düsen- und Betttemperatur, ob ein geschlossener Drucker und eine gehärtete Düse nötig sind und wie getrocknet wird. Darunter folgen Karten pro Material mit Bewertungen (Festigkeit, Hitze, UV, Flexibilität, Einfachheit), Eigenschaften, typischem Einsatz und Tipps sowie Hinweise zur Lagerung. Oben lässt sich nach Gruppe filtern.

Druck-, Bett- und Trocknungswerte stammen aus dem Bambu Lab Wiki (Filament Guide und Dry Filament). Die Bewertungen sind grobe Richtwerte. Maßgeblich sind immer die Angaben auf der Spule und im Datenblatt des Herstellers. Die längeren Beschreibungen gibt es auf Deutsch und Englisch; in den übrigen Sprachen erscheinen sie auf Englisch.

## Datensicherung

Unter **Einstellungen → Datensicherung** kopierst oder lädst du eine Sicherung aller Daten (Einstellungen, Produkte, Aufträge, Protokoll, Sprache, Währung, Farbthema). Auf dem anderen Gerät fügst du sie ein oder lädst die Datei und tippst auf „Importieren“. Vorhandene Daten werden dabei überschrieben. In der Vorschau bei Claude ist nur das Kopieren möglich, auf GitHub Pages auch das Herunterladen als Datei.

Die Sicherung enthält auch die Fotos aus der Browser-Datenbank. Unter der Datensicherung zeigt die App, wie viel Speicher belegt ist: die Daten im Browser-Speicher (begrenzt auf etwa 5 MB), die Fotos in der Browser-Datenbank und, falls der Browser es meldet, den freien Platz. Die App bittet den Browser außerdem, die Daten dauerhaft zu behalten.

## Fehlermeldungen

Fehler und Warnungen erscheinen als farbiger Balken, der vom oberen Bildschirmrand hereinfährt: **rot** für Fehler (verschwindet nach etwa 14 Sekunden), **orange** für Warnungen (etwa 9 Sekunden). Mit ✕ schließt du ihn sofort. Kommen mehrere Meldungen zusammen, zeigt der Balken „+n weitere Meldungen“ und blendet sie nacheinander ein.

| Meldung | Typ | Wann |
|---|---|---|
| Keine Werte in der Datei gefunden: Projektdatei ohne Slice-Daten | Fehler | 3MF-Projektdatei, die nicht geslict ist |
| Keine Werte in der Datei gefunden: keine gültige 3MF-Datei | Fehler | Datei ist beschädigt oder kein 3MF |
| Datei konnte in diesem Browser nicht gelesen werden | Fehler | Browser kann die Datei nicht entpacken |
| n Dateien konnten nicht gelesen werden | Fehler | Beim Import mehrerer Dateien |
| Gewinnmarge und Plattformgebühr ergeben 100 % oder mehr | Warnung / Fehler | Bei der Eingabe bzw. beim Anlegen eines Angebots oder Auftrags |
| Kein gültiger Preis | Fehler | Angebot oder Auftrag ohne berechenbaren Preis |
| Rechnung unvollständig | Warnung | Beim Öffnen einer Rechnung mit fehlenden Pflichtangaben |
| Drucken ist in der Vorschau bei Claude gesperrt | Warnung | Druckknopf in der Claude-Vorschau |
| Daten konnten nicht gespeichert werden (Speicher voll) | Fehler | Browser-Speicher voll, z. B. durch viele Fotos |
| Bild konnte nicht gelesen werden | Fehler | Ungültiges Foto im Produktkatalog |
| Die Sicherungsdatei ist ungültig oder beschädigt | Fehler | Import einer falschen Sicherung |
| Kopieren nicht möglich | Warnung | Zwischenablage gesperrt; Sicherung steht im Textfeld |
| Live-Wechselkurse sind nicht erreichbar | Warnung | Einmal pro Sitzung bei einer anderen Währung als EUR |
| Bitte eine Aufgabe und ein Intervall über 0 eingeben | Warnung | Leere Wartungsaufgabe |
| Keine neuen Kunden gefunden | Warnung | Kundenübernahme ohne neue Namen |
| Unerwarteter Fehler | Fehler | Jeder andere Programmfehler, mit Fehlertext. Fehler aus fremden Skripten (z. B. vom Browser beim Teilen oder von Browser-Erweiterungen) werden nicht angezeigt, weil sie nichts mit dem Kalkulator zu tun haben. |

## Datenspeicherung

Alle Daten werden im `localStorage` deines Browsers gespeichert: Einstellungen unter `druckkalk-v1`, Produkte unter `druckkalk-prod`, Aufträge unter `druckkalk-orders`, das Protokoll unter `druckkalk-log`, die Drucker unter `druckkalk-printers`, Angebote unter `druckkalk-quotes`, Firmendaten unter `druckkalk-firm`, Kunden unter `druckkalk-customers`, Wartungsaufgaben unter `druckkalk-maint`, Fotos unter `druckkalk-img:…`, die Nummernkreise unter `druckkalk-seq`, Sprache, Währung und Farbthema unter `druckkalk-lang`, `druckkalk-cur` und `druckkalk-th`, der gewählte Verkaufskanal unter `druckkalk-ch`, deine angepassten Kanalgebühren unter `druckkalk-channels` und der Warenkorb unter `druckkalk-cart`. Die Teile eines Sets stehen in den Einstellungen bzw. beim gespeicherten Produkt. Fotos liegen in der Browser-Datenbank (IndexedDB) `druckkalk`, Speicherbereich `img`; Fotos aus älteren Versionen werden beim ersten Start automatisch dorthin verschoben. Sichere deine Daten regelmäßig über die Datensicherung, besonders auf dem iPhone. Es werden keine Daten an einen Server übertragen. Die Werte gelten nur für dieses Gerät und diesen Browser. Safari kann gespeicherte Webseitendaten löschen, wenn die Seite lange nicht geöffnet wurde.

## Hinweise zum Verkauf in Deutschland

Dieses Programm ersetzt keine Steuer- oder Rechtsberatung. Bitte prüfe diese Punkte selbst oder mit einem Steuerberater und der IHK:

- Der regelmäßige Verkauf ist ein Gewerbe und muss angemeldet werden.
- Die Kleinunternehmerregelung hat Umsatzgrenzen (nach den zuletzt geprüften Angaben 25.000 € im Vorjahr und 100.000 € im laufenden Jahr, jeweils netto). Bitte aktuelle Werte prüfen.
- Viele Modelle von Plattformen wie Printables oder Thingiverse sind nur für nichtkommerzielle Nutzung freigegeben. Verkaufe nur eigene Designs oder Modelle mit passender Lizenz, und achte auf Marken- und Urheberrechte.
- Für Online-Verkäufe gelten Impressum, Widerrufsbelehrung und Produktsicherheitsvorgaben (GPSR). Bei Verpackungen kommt die Registrierung bei LUCID dazu.

## Lizenz

Der 3D-Druck Kalkulator steht unter der GNU General Public License, Version 3 (GPL-3.0). Der vollständige Text liegt in der Datei `LICENSE` im Repository.

Die Symbole stammen aus [Tabler Icons](https://tabler.io/icons) (MIT-Lizenz, Copyright (c) 2020-2026 Paweł Kuna). Sie sind direkt in die Datei eingebaut und funktionieren auch offline; der Lizenztext steht am Ende der `index.html`.
