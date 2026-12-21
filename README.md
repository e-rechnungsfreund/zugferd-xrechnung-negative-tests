# Negativ-Testdateien für E-Rechnungen (XRechnung, EN 16931)

Eine Sammlung von E-Rechnungen, in der **jede Datei genau eine Prüfregel verletzt**. Wer Rechnungssoftware baut,
testet damit seine Fehlerbehandlung: Datei einlesen oder prüfen lassen, die erwartete Meldung mit der eigenen
vergleichen.

- `valid/xrechnung-cii.xml` – die gültige Basisrechnung (XRechnung 3.0, UN/CEFACT CII).
- `cii/<Regel-ID>.xml` – je Prüfregel eine Kopie der Basisrechnung mit der kleinsten Änderung, die genau diese
  Regel verletzt.
- `index.json` – das Verzeichnis aller Dateien (Aufbau unten).

## Wie die Dateien entstehen

Ein Generator ändert die Basisrechnung je Regel an einer Stelle (Element entfernen, Wert ändern, Element einfügen)
und prüft jede Datei mit denselben Prüfern wie die Prüfseite der Anwendung:

- **KoSIT-Validator** mit der offiziellen Prüfkonfiguration für XRechnung (Schema, EN-16931- und
  XRechnung-Schematron),
- **Mustang** (Mustangproject),
- **Saxon** mit dem Factur-X-/ZUGFeRD-Schematron – nur für Nicht-XRechnung-Dateien; für XRechnung ist er nicht
  zuständig.

Eine Datei kommt nur in die Sammlung, wenn die Prüfer zusammen **genau die Zielregel** melden (als Fehler oder
Warnung) und sonst nichts. Die Basisrechnung selbst geht bei allen Prüfern ohne Meldung durch. Welche Prüfer die
Regel gemeldet haben, steht in `reported_by`; andere Prüfer können die Regel je nach Stand anders oder gar nicht
melden.

Nicht jede Regel lässt sich isoliert verletzen: Manche Regeln schlagen immer zusammen mit einer anderen an (z. B.
fehlende Telefonnummer des Verkäuferkontakts: BR-DE-6 und BR-DE-27). Für solche Regeln gibt es (noch) keine Datei.

## Dateien

Je Datei die verletzte Regel und die Seite mit Erklärung, Ursachen und Behebung der Regel.

| Datei | Regel | Schwere | Änderung | Prüfregel-Seite |
|---|---|---|---|---|
| [`valid/xrechnung-cii.xml`](valid/xrechnung-cii.xml) | – | – | gültige Basisrechnung (XRechnung 3.0 (UN/CEFACT CII)), ohne Meldung | – |
| [`cii/BR-06.xml`](cii/BR-06.xml) | `BR-06` | error | Name des Verkäufers (BT-27) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-06/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-06/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-07.xml`](cii/BR-07.xml) | `BR-07` | error | Name des Käufers (BT-44) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-07/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-07/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-30.xml`](cii/BR-30.xml) | `BR-30` | error | Ende des Positionszeitraums (BT-135) vor dessen Beginn (BT-134). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-30/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-30/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-62.xml`](cii/BR-62.xml) | `BR-62` | error | Schema der elektronischen Adresse des Verkäufers (BT-34-1) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-62/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-62/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-63.xml`](cii/BR-63.xml) | `BR-63` | error | Schema der elektronischen Adresse des Käufers (BT-49-1) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-63/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-63/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CL-14.xml`](cii/BR-CL-14.xml) | `BR-CL-14` | error | Ländercode des Käufers (BT-55) XX, kein ISO-3166-Code. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-cl-14/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-cl-14/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CL-16.xml`](cii/BR-CL-16.xml) | `BR-CL-16` | error | Code des Zahlungsmittels (BT-81) 999, nicht in UNTDID 4461. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-cl-16/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-cl-16/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CL-23.xml`](cii/BR-CL-23.xml) | `BR-CL-23` | error | Einheit (BT-130, BT-150) Q99, nicht in UN/ECE Rec. 20/21. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-cl-23/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-cl-23/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CL-25.xml`](cii/BR-CL-25.xml) | `BR-CL-25` | error | Schema der elektronischen Adresse des Käufers (BT-49-1) XX, nicht in der EAS-Codeliste. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-cl-25/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-cl-25/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CO-09.xml`](cii/BR-CO-09.xml) | `BR-CO-09` | error | Umsatzsteuer-ID des Verkäufers (BT-31) ohne Länderpräfix. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-co-09/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-co-09/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CO-14.xml`](cii/BR-CO-14.xml) | `BR-CO-14` | error | Umsatzsteuer-Gesamtbetrag (BT-110) passt nicht zur Summe der Aufschlüsselung (BT-117); Brutto- und Zahlbetrag folgerichtig angepasst. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-co-14/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-co-14/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CO-15.xml`](cii/BR-CO-15.xml) | `BR-CO-15` | error | Bruttobetrag (BT-112) ist nicht Nettobetrag plus Umsatzsteuer; Zahlbetrag folgerichtig angepasst. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-co-15/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-co-15/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-CO-16.xml`](cii/BR-CO-16.xml) | `BR-CO-16` | error | Zahlbetrag (BT-115) ist nicht Bruttobetrag minus Vorauszahlung. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-co-16/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-co-16/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-1.xml`](cii/BR-DE-1.xml) | `BR-DE-1` | error | Zahlungsanweisungen (BG-16) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-1/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-1/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-10.xml`](cii/BR-DE-10.xml) | `BR-DE-10` | error | Ort der Lieferanschrift (BT-77) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-10/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-10/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-11.xml`](cii/BR-DE-11.xml) | `BR-DE-11` | error | Postleitzahl der Lieferanschrift (BT-78) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-11/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-11/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-15.xml`](cii/BR-DE-15.xml) | `BR-DE-15` | error | Käuferreferenz/Leitweg-ID (BT-10) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-15/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-15/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-17.xml`](cii/BR-DE-17.xml) | `BR-DE-17` | warning | Rechnungsart (BT-3) auf 383 (Belastungsanzeige) gesetzt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-17/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-17/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-18.xml`](cii/BR-DE-18.xml) | `BR-DE-18` | error | Skonto-Angabe in den Zahlungsbedingungen (BT-20) mit BASIS= statt BASISBETRAG=. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-18/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-18/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-19.xml`](cii/BR-DE-19.xml) | `BR-DE-19` | warning | Prüfziffer der IBAN (BT-84) verfälscht. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-19/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-19/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-2.xml`](cii/BR-DE-2.xml) | `BR-DE-2` | error | Kontakt des Verkäufers (BG-6) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-2/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-2/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-20.xml`](cii/BR-DE-20.xml) | `BR-DE-20` | warning | SEPA-Lastschrift (Code 59) mit falscher Prüfziffer in der IBAN des Käufers (BT-91). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-20/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-20/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-23-b.xml`](cii/BR-DE-23-b.xml) | `BR-DE-23-b` | error | Überweisung (Code 58) zusätzlich mit Kartenangaben (BG-18). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-23-b/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-23-b/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-24-a.xml`](cii/BR-DE-24-a.xml) | `BR-DE-24-a` | error | Kartenzahlung (Code 54) ohne Kartenangaben (BG-18). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-24-a/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-24-a/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-24-b.xml`](cii/BR-DE-24-b.xml) | `BR-DE-24-b` | error | Kartenzahlung (Code 54) mit Kartenangaben, aber zusätzlich mit Überweisungskonto (BG-17). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-24-b/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-24-b/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-25-b.xml`](cii/BR-DE-25-b.xml) | `BR-DE-25-b` | error | Vollständige Lastschrift (Code 59), zusätzlich mit Überweisungskonto (BG-17). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-25-b/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-25-b/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-26.xml`](cii/BR-DE-26.xml) | `BR-DE-26` | warning | Rechnungsart (BT-3) auf 384 (Rechnungskorrektur) gesetzt, ohne Bezug auf die Vorrechnung (BG-3). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-26/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-26/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-27.xml`](cii/BR-DE-27.xml) | `BR-DE-27` | warning | Telefonnummer des Verkäuferkontakts (BT-42) mit nur zwei Ziffern. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-27/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-27/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-28.xml`](cii/BR-DE-28.xml) | `BR-DE-28` | warning | E-Mail-Adresse des Verkäuferkontakts (BT-43) ohne @-Zeichen. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-28/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-28/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-3.xml`](cii/BR-DE-3.xml) | `BR-DE-3` | error | Ort des Verkäufers (BT-37) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-3/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-3/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-30.xml`](cii/BR-DE-30.xml) | `BR-DE-30` | error | Lastschrift (Code 59) ohne Gläubiger-Identifikationsnummer (BT-90). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-30/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-30/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-4.xml`](cii/BR-DE-4.xml) | `BR-DE-4` | error | Postleitzahl des Verkäufers (BT-38) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-4/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-4/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-5.xml`](cii/BR-DE-5.xml) | `BR-DE-5` | error | Kontaktstelle des Verkäufers (BT-41) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-5/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-5/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-8.xml`](cii/BR-DE-8.xml) | `BR-DE-8` | error | Ort des Käufers (BT-52) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-8/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-8/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-DE-9.xml`](cii/BR-DE-9.xml) | `BR-DE-9` | error | Postleitzahl des Käufers (BT-53) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-9/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-de-9/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-TMP-2.xml`](cii/BR-TMP-2.xml) | `BR-TMP-2` | error | Anlage (BG-24) mit Ortsangabe (BT-124), die keine absolute URL ist. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-tmp-2/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-tmp-2/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/BR-TMP-3.xml`](cii/BR-TMP-3.xml) | `BR-TMP-3` | error | Basismenge des Bruttopreises (BT-149) weicht von der des Nettopreises ab. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/br-tmp-3/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/br-tmp-3/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R001.xml`](cii/PEPPOL-EN16931-R001.xml) | `PEPPOL-EN16931-R001` | error | Prozesskennung (BT-23) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r001/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r001/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R008.xml`](cii/PEPPOL-EN16931-R008.xml) | `PEPPOL-EN16931-R008` | error | Leere Bemerkung (BT-22) eingefügt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r008/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r008/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R010.xml`](cii/PEPPOL-EN16931-R010.xml) | `PEPPOL-EN16931-R010` | error | Elektronische Adresse des Käufers (BT-49) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r010/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r010/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R020.xml`](cii/PEPPOL-EN16931-R020.xml) | `PEPPOL-EN16931-R020` | error | Elektronische Adresse des Verkäufers (BT-34) entfernt. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r020/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r020/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R046.xml`](cii/PEPPOL-EN16931-R046.xml) | `PEPPOL-EN16931-R046` | error | Bruttopreis (BT-148) höher als der Nettopreis, ohne Rabatt (BT-147). | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r046/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r046/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R101.xml`](cii/PEPPOL-EN16931-R101.xml) | `PEPPOL-EN16931-R101` | error | Positionsbezogene Objektkennung (BT-128) mit Typ 916 statt 130. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r101/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r101/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R110.xml`](cii/PEPPOL-EN16931-R110.xml) | `PEPPOL-EN16931-R110` | error | Beginn des Positionszeitraums (BT-134) vor dem Rechnungszeitraum. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r110/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r110/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R111.xml`](cii/PEPPOL-EN16931-R111.xml) | `PEPPOL-EN16931-R111` | error | Ende des Positionszeitraums (BT-135) nach dem Rechnungszeitraum. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r111/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r111/?mtm_campaign=entwickler-negativtestdateien) |
| [`cii/PEPPOL-EN16931-R121.xml`](cii/PEPPOL-EN16931-R121.xml) | `PEPPOL-EN16931-R121` | error | Basismenge des Preises (BT-149) 0. | [deutsch](https://www.e-rechnungsfreund.de/de/pruefregeln/peppol-en16931-r121/?mtm_campaign=entwickler-negativtestdateien), [english](https://www.e-rechnungsfreund.de/en/validation-rules/peppol-en16931-r121/?mtm_campaign=entwickler-negativtestdateien) |

## `index.json`

```json
{
  "index_version": 1,
  "validation_config": {
    "kosit_configuration": "xrechnung-3.0.2-validator-configuration-2026-08-31",
    "mustang": "2.26.0",
    "facturx_rules": "Factur-X 1.09.2 / ZUGFeRD 2.5"
  },
  "rule_page_base_url": "https://www.e-rechnungsfreund.de",
  "base_files": [{"file": "valid/xrechnung-cii.xml", "format": "XRechnung 3.0 (UN/CEFACT CII)", "syntax": "CII"}],
  "files": [
    {
      "file": "cii/BR-DE-15.xml",
      "rule_id": "BR-DE-15",
      "severity": "error",
      "format": "XRechnung 3.0 (UN/CEFACT CII)",
      "syntax": "CII",
      "base_file": "valid/xrechnung-cii.xml",
      "change": {"de": "Käuferreferenz/Leitweg-ID (BT-10) entfernt.", "en": "Buyer reference (BT-10) removed."},
      "expected_message": "[BR-DE-15] Das Element \"Buyer reference\" (BT-10) muss übermittelt werden.",
      "reported_by": ["kosit", "mustang"],
      "rules_version": "XRechnung (CII): xrechnung-3.0.2-validator-configuration-2026-08-31",
      "rule_page": {"de": "https://www.e-rechnungsfreund.de/de/pruefregeln/br-de-15/?mtm_campaign=entwickler-negativtestdateien", "en": "https://www.e-rechnungsfreund.de/en/validation-rules/br-de-15/?mtm_campaign=entwickler-negativtestdateien"}
    }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `file` | Pfad der Datei in dieser Sammlung |
| `rule_id` | verletzte Prüfregel (Schreibweise wie in der Regelquelle) |
| `severity` | `error` (Rechnung ungültig) oder `warning` (Hinweis, Rechnung bleibt gültig) |
| `format`, `syntax` | Format und Syntax der Datei |
| `base_file` | gültige Ausgangsdatei; der Unterschied zu ihr ist die Änderung |
| `change` | was gegenüber der Basisrechnung geändert wurde (deutsch/englisch) |
| `expected_message` | Meldung, wie sie der erste meldende Prüfer ausgibt (KoSIT vor Mustang vor Saxon) |
| `reported_by` | Prüfer, die die Regel gemeldet haben |
| `rules_version` | Regelquelle und deren Stand |
| `rule_page` | Seite mit Erklärung, Ursachen und Behebung der Regel (deutsch/englisch) |

Jede Fassung der Sammlung gilt für den Stand der Prüfkonfiguration in `validation_config`; für andere Stände der
Regeln können die Meldungen abweichen.

## Lizenz

Die eigenen Inhalte dieser Sammlung (XML-Dateien, `index.json` ohne die zitierten Meldungstexte, Beschreibungen)
stehen unter **CC0 1.0** (gemeinfrei, Rechtstext in [LICENSE.md](LICENSE.md), Erläuterung und Ausnahmen in
[NOTICE.md](NOTICE.md)): Nutzung, Änderung und Weitergabe ohne Bedingungen, auch kommerziell.

## Quellen der Regel-IDs und Meldungstexte

Die Regel-IDs und die Meldungstexte in `expected_message` stammen aus den offiziellen Prüfregeln und werden hier
mit Quellenangabe zitiert. Für sie gelten die Lizenzen der Quellen (Lizenzdateien der Quell-Repos geprüft am
08.12.2026):

| Quelle | Regeln | Lizenz |
|---|---|---|
| [XRechnung-Schematron](https://projekte.kosit.org/xrechnung/xrechnung-schematron) der KoSIT, ausgeliefert in der [Prüfkonfiguration für XRechnung](https://github.com/itplr-kosit/validator-configuration-xrechnung) | `BR-DE-…`, `BR-TMP-…`, `PEPPOL-EN16931-…` (XRechnung-Fassung) | Apache License 2.0 ([Schematron](https://github.com/itplr-kosit/xrechnung-schematron/blob/master/LICENSE), [Prüfkonfiguration](https://github.com/itplr-kosit/validator-configuration-xrechnung/blob/master/LICENSE)) |
| [EN-16931-Schematron](https://github.com/ConnectingEurope/eInvoicing-EN16931) (CEN/TC 434, Connecting Europe) | `BR-…`, `BR-CO-…`, `BR-CL-…`, `BR-S-…` u. a. | EUPL 1.2 ([LICENSE.txt](https://github.com/ConnectingEurope/eInvoicing-EN16931/blob/master/LICENSE.txt)) |
| [Mustangproject](https://github.com/ZUGFeRD/mustangproject) | Meldungen von Mustang | Apache License 2.0 ([LICENSE](https://github.com/ZUGFeRD/mustangproject/blob/master/LICENSE)) |

Die Basisrechnung ist frei erfunden (Namen, Anschriften, Umsatzsteuer-ID und IBAN sind Beispielwerte); sie ist
nicht aus der XRechnung-Testsuite abgeleitet.

## Hinweise

- Die Dateien sind Testdaten. Sie zeigen, welche Meldung eine Regel auslöst, nicht wie eine korrekte Rechnung für
  einen bestimmten Fall aussieht.
- Andere Prüfer oder andere Stände der Regeln können zusätzliche oder andere Meldungen liefern.
