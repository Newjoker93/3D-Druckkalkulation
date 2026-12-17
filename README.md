# 3D-Druck Kalkulator

Ein kostenloser Preisrechner für 3D-gedruckte Teile. Du gibst Gewicht, Druckzeit und Stückzahl ein und erhältst sofort die Selbstkosten, den empfohlenen Verkaufspreis und deinen Gewinn pro Stück. Das Programm besteht aus **einer einzigen HTML-Datei**, läuft komplett im Browser und braucht weder Server noch Konto noch Installation.

## Funktionen

- Berechnung von Filament-, Strom- und Geräteverschleißkosten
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
- Menü mit vier Bereichen: Kalkulator, Aufträge, Auswertung und Protokoll
- Auftragsverwaltung mit Kunde, Status, Termin und Notiz
- Auswertung mit Kennzahlen, Monatsdiagramm, Top-Produkten und Kleinunternehmergrenze
- Wartungs- und Druckprotokoll, das echten Verschleiß pro Stunde und echte Fehldruckquote ermittelt
- Datensicherung zum Übertragen aller Daten auf ein anderes Gerät
- Neun Farbthemen: Violett, Blau, Grün, edles Weiß, neutrales Dunkel, Sonnenuntergang, Rot, Gold und Rosa
- Eigene Einstellungen und Farbthema werden im Browser gespeichert
- Mobil und am PC nutzbar, auf breiten Bildschirmen mit mehreren Spalten nebeneinander

## Benutzung

1. Datei `index.html` im Browser öffnen (Doppelklick genügt, oder über GitHub Pages).
2. Unter **Deine Einstellungen** Filamentpreis, Strompreis, Material/Leistung, Stundenlohn und weitere Kosten eintragen.
3. Unter **Das Teil** Gewicht, Support-/Purge-Abfall, Druckzeit, Stückzahl und Nachbearbeitungszeit eingeben.
4. Den Verkaufspreis oben, die Aufschlüsselung unter **Kosten pro Stück** und die Rabattpreise unter **Mengenrabatt** ablesen.
5. Oben rechts über die Farbpunkte das gewünschte Farbthema wählen.

Auf dem iPhone: In Safari auf das Teilen-Symbol tippen und „Zum Home-Bildschirm" wählen, dann startet der Kalkulator wie eine App.

## Eingabefelder

### Das Teil

| Feld | Bedeutung |
|---|---|
| Gewicht Teil (g) | Filamentgewicht des fertigen Teils laut Slicer |
| Support/Purge-Abfall (g) | Zusätzliches Material für Stützen, Reinigungsblöcke und Farbwechsel |
| Druckzeit Stunden / Minuten | Dauer eines Druckvorgangs laut Slicer |
| Stückzahl | Anzahl der Teile in der Bestellung |
| Nachbearbeitung (Min.) | Arbeitszeit pro Stück (Stützen entfernen, Schleifen, Verpacken) |

### Deine Einstellungen

| Feld | Bedeutung | Startwert |
|---|---|---|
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

In einer eigenen Zeile unter Sprache und Währung wählst du zwischen Schwarz, Weiß, Violett, Blau, Grün, Sonnenuntergang, Rot, Gold und Rosa. Beim ersten Öffnen ist Gold voreingestellt. Die Wahl wird im Browser gespeichert.

## Layout

Das Layout passt sich der Fensterbreite an: eine Spalte auf dem Handy und zwei Spalten ab etwa 700 Pixel. Ab etwa 1000 Pixel Fensterbreite steht oben eine breite Ergebnisleiste mit Verkaufspreis und Gewinn über die ganze Breite, darunter drei Spalten: Das Teil, Deine Einstellungen sowie Kosten pro Stück mit Mengenrabatt.

## Aufträge

Im Kalkulator legt der Knopf „Als Auftrag übernehmen“ die aktuelle Berechnung als Auftrag an: Produktname (aus dem Feld „Produktname“ der Produktliste, sonst „Auftrag n“), Menge, Preis pro Stück, Gesamtpreis, Versand, Gewinn, Materialverbrauch und Druckzeit werden dabei festgehalten. Spätere Änderungen im Kalkulator ändern bestehende Aufträge nicht.

Im Bereich **Aufträge** trägst du Kunde, Termin und Notiz ein und setzt den Status: angefragt, in Druck, versendet, bezahlt oder storniert. Die Farbe am linken Rand zeigt den Status. Oben filterst du nach Status, „Offen“ zeigt angefragte und laufende Aufträge. Die Zahl im Menü zeigt die offenen Aufträge. Löschen geht mit zweimaligem Tippen.

## Auswertung

Gezählt werden nur Aufträge mit Status in Druck, versendet oder bezahlt, jeweils ohne MwSt. Der Umsatz enthält den Versand, der dem Kunden berechnet wird.

- **Kennzahlen** für das gewählte Jahr: Umsatz, Gewinn, Aufträge, Druckstunden, durchschnittliche Marge und offene Aufträge
- **Monatsdiagramm** mit Umsatz (blau) und Gewinn (grün); ein Tipp auf einen Monat zeigt die Werte
- **Top-Produkte** nach Umsatz
- **Kleinunternehmergrenze**: Umsatz des laufenden Kalenderjahres im Verhältnis zur Grenze von 25.000 € (für das Folgejahr) und 100.000 € (im laufenden Jahr). Die Anzeige ist nur ein Richtwert und keine Steuerberatung.

## Protokoll

Hier trägst du **Ersatzteile**, **Wartungen** und **Fehldrucke** ein, jeweils mit Datum, Beschreibung, Kosten, verlorener Druckzeit und verlorenem Material.

Daraus ermittelt die App:

```
Verschleiß pro Druckstunde = Kosten aller Ersatzteile und Wartungen / Druckstunden
Fehldruckquote             = verlorene Druckzeit der Fehldrucke / Druckstunden × 100
```

Als Druckstunden zählen die Aufträge mit Status in Druck, versendet oder bezahlt plus die verlorene Zeit der Fehldrucke. Alternativ trägst du die Gesamtstunden laut Drucker ein. Die Werte erscheinen erst ab 20 Druckstunden. Mit „In Kalkulator übernehmen“ ersetzt du die Platzhalter im Kalkulator durch deine gemessenen Werte.

## Datensicherung

Unter **Auswertung → Datensicherung** kopierst oder lädst du eine Sicherung aller Daten (Einstellungen, Produkte, Aufträge, Protokoll, Sprache, Währung, Farbthema). Auf dem anderen Gerät fügst du sie ein oder lädst die Datei und tippst auf „Importieren“. Vorhandene Daten werden dabei überschrieben. In der Vorschau bei Claude ist nur das Kopieren möglich, auf GitHub Pages auch das Herunterladen als Datei.

## Datenspeicherung

Alle Daten werden im `localStorage` deines Browsers gespeichert: Einstellungen unter `druckkalk-v1`, Produkte unter `druckkalk-prod`, Aufträge unter `druckkalk-orders`, das Protokoll unter `druckkalk-log`, die Druckerstunden unter `druckkalk-ph`, Sprache, Währung und Farbthema unter `druckkalk-lang`, `druckkalk-cur` und `druckkalk-th`. Sichere deine Daten regelmäßig über die Datensicherung, besonders auf dem iPhone. Es werden keine Daten an einen Server übertragen. Die Werte gelten nur für dieses Gerät und diesen Browser. Safari kann gespeicherte Webseitendaten löschen, wenn die Seite lange nicht geöffnet wurde.

## Veröffentlichung mit GitHub Pages

1. Die Datei als `index.html` in das Repository hochladen.
2. Unter **Settings → Pages** die Veröffentlichung vom Hauptzweig (`main`) aktivieren.
3. Die angezeigte Adresse an Freunde schicken, sie funktioniert in jedem Browser, auch in Safari auf dem iPhone.

## Hinweise zum Verkauf in Deutschland

Dieses Programm ersetzt keine Steuer- oder Rechtsberatung. Bitte prüfe diese Punkte selbst oder mit einem Steuerberater und der IHK:

- Der regelmäßige Verkauf ist ein Gewerbe und muss angemeldet werden.
- Die Kleinunternehmerregelung hat Umsatzgrenzen (nach den zuletzt geprüften Angaben 25.000 € im Vorjahr und 100.000 € im laufenden Jahr, jeweils netto). Bitte aktuelle Werte prüfen.
- Viele Modelle von Plattformen wie Printables oder Thingiverse sind nur für nichtkommerzielle Nutzung freigegeben. Verkaufe nur eigene Designs oder Modelle mit passender Lizenz, und achte auf Marken- und Urheberrechte.
- Für Online-Verkäufe gelten Impressum, Widerrufsbelehrung und Produktsicherheitsvorgaben (GPSR). Bei Verpackungen kommt die Registrierung bei LUCID dazu.

## Lizenz

[Hier die gewählte Lizenz eintragen, z. B. MIT. Die Lizenzdatei `LICENSE` im Repository ablegen.]
