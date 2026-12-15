# 3D-Druck Kalkulator

Ein kostenloser Preisrechner für 3D-gedruckte Teile. Du gibst Gewicht, Druckzeit und Stückzahl ein und erhältst sofort die Selbstkosten, den empfohlenen Verkaufspreis und deinen Gewinn pro Stück. Das Programm besteht aus **einer einzigen HTML-Datei**, läuft komplett im Browser und braucht weder Server noch Konto noch Installation.

## Funktionen

- Berechnung von Filament-, Strom- und Geräteverschleißkosten
- Materialauswahl (PLA, PETG/TPU, ABS/ASA, PC/PA/CF), die die typische Druckerleistung voreinstellt
- Nachbearbeitung zum eigenen Stundenlohn, Verpackung und Rücklage für Fehldrucke
- Versandkosten, prozentuale und feste Plattformgebühren, monatliche Fixkosten
- Wunschmarge als Prozentsatz vom Verkaufspreis
- Optionale Mehrwertsteuer (für Nicht-Kleinunternehmer)
- Aufschlüsselung aller Kosten pro Stück
- Eigene Einstellungen werden im Browser gespeichert
- Dunkles Design im Stil eines Smart-Home-Wandpanels, mobil und am PC nutzbar

## Benutzung

1. Datei `index.html` im Browser öffnen (Doppelklick genügt, oder über GitHub Pages).
2. Unter **Deine Einstellungen** Filamentpreis, Strompreis, Material/Leistung, Stundenlohn und weitere Kosten eintragen.
3. Unter **Das Teil** Gewicht, Support-/Purge-Abfall, Druckzeit, Stückzahl und Nachbearbeitungszeit eingeben.
4. Den Verkaufspreis oben und die Aufschlüsselung unter **Kosten pro Stück** ablesen.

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
| Verschleiß Drucker (€/h) | Anteil für Düsen, Platten, Wartung, Anschaffung | 0,30 |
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

Zwei Schalter steuern außerdem:

- **MwSt. aufschlagen:** schlägt die MwSt. auf den Preis auf. Für Kleinunternehmer ausgeschaltet lassen.
- **Versand dem Kunden berechnen:** Ist er aktiv, wird der Versand zusätzlich zum Teilepreis ausgewiesen. Ist er aus, trägst du den Versand selbst, und er fließt anteilig in die Selbstkosten ein.

Die Startwerte sind Beispielwerte. Bitte passe sie an dein Gerät, dein Material und deine tatsächlichen Kosten an.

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
Arbeit             = Nachbearbeitung(min) / 60 × Stundenlohn
Basiskosten        = Material + Strom + Verschleiß + Arbeit + Verpackung
Fehldruck-Rücklage = Basiskosten × Fehldruckquote
Fixkostenanteil    = Fixkosten pro Monat / Verkaufte Teile pro Monat
Versandanteil      = Versand / Stückzahl          (nur wenn du den Versand trägst)

Selbstkosten       = Basiskosten + Fehldruck-Rücklage + Fixkostenanteil + Versandanteil
Feste Gebühr/Stück = Feste Plattformgebühr / Stückzahl

Netto-Preis        = (Selbstkosten + Feste Gebühr/Stück) / (1 − Marge − Plattformgebühr%)
Plattformgebühr    = Netto-Preis × Plattformgebühr% + Feste Gebühr/Stück
Gewinn             = Netto-Preis − Plattformgebühr − Selbstkosten
Verkaufspreis      = Netto-Preis                    (mit MwSt.: Netto-Preis × (1 + MwSt.))
```

Marge und prozentuale Plattformgebühr beziehen sich auf den Verkaufspreis, nicht auf die Selbstkosten. Ergeben beide zusammen 100 % oder mehr, zeigt der Kalkulator „Marge zu hoch". Der Versand, den du dem Kunden berechnest, wird nicht mit MwSt. aufgeschlagen, gib ihn deshalb brutto ein.

## Datenspeicherung

Alle Einstellungen werden im `localStorage` deines Browsers unter dem Schlüssel `druckkalk-v1` gespeichert. Es werden keine Daten an einen Server übertragen. Die Werte gelten nur für dieses Gerät und diesen Browser. Safari kann gespeicherte Webseitendaten löschen, wenn die Seite lange nicht geöffnet wurde.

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
