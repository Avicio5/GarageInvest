# Content-Plan garagenkapital.de (intern, nicht öffentlich)

Diese Datei steuert die wöchentliche Routine. Über `_redirects` ist `/ops/*` öffentlich gesperrt (404).
Die Routine liest sie zu Beginn jedes Laufs und schreibt sie am Ende fort.

## Daten-Check-Rotation (pro Lauf die nächste offene Gruppe, danach von vorn)

| Gruppe | Seiten | Zuletzt geprüft |
|---|---|---|
| 1 | nrw.html, ruhrgebiet.html, essen.html, duisburg.html | 2026-12-01 (Einwohner/Fakten korrigiert; Kaufpreise/Mieten nicht verifizierbar, Portale blocken Abruf) |
| 2 | dortmund.html, bochum.html, gelsenkirchen.html, oberhausen.html | 2026-12-01 (Einwohner IT.NRW, RUB-Studierende, Centro korrigiert; Preise/Mieten nicht verifizierbar) |
| 3 | duesseldorf.html, koeln.html, krefeld.html, wuppertal.html | 2026-12-06 (Düsseldorf ~620k EW, TG-Preise/-Mieten, unbelegtes „verdreifacht“ ersetzt; Köln TG 15–40k €/80–200 €, „nach München und Berlin“ entfernt; Krefeld ~231k, Wuppertal ~358k EW = Seiten ok; Stichprobe immobilo.de) |
| 4 | muelheim.html, dinslaken.html, voerde.html, wesel.html, huenxe.html, angebote.html, anbieter-vergleich.html | 2026-12-13 (Mülheim ~173k EW, Mieten per Stichprobe Kleinanzeigen/immosuchmaschine neu → Rendite/KPI/Meta/Ruhrgebiet/Rechner; Dinslaken ~67k statt 78k EW; Hünxe ~13.700 EW; Voerde/Wesel ok; Anbieter-Vergleich AfA korrigiert; angebote.html-Inserate nicht prüfbar) |
| 5 | ratgeber-steuern.html, abschreibung-garage-stellplatz.html, garage-verkaufen.html, faq.html | 2026-12-20 (§§ 4, 18, 19 UStG, §§ 7, 23 EStG gegen gesetze-im-internet.de geprüft; Steuern: Verzicht auf § 19, Wohnungsmieten zählen nicht mit, Voranmeldung korrigiert; AfA: neuer Abschnitt Nutzungsdauer; garage-verkaufen und faq inhaltlich ok, unverändert) |
| 6 | ratgeber-finanzierung.html, garagen-finanzieren-hebeleffekt.html, finanzierungsrechner.html, garage-vs-etf.html | – |
| 7 | garagen-als-kapitalanlage.html, ratgeber-einsteiger.html, fallstudie-garage-8000-euro-nrw.html, garagen-renditerechner.html, garagenwert-rechner.html | – |
| 8 | mietvertrag-garage-stellplatz.html, kaution-garage-stellplatz.html, mietanpassung-mieterhoehung-garage.html, kuendigung-garagenmietvertrag.html | – |
| 9 | nebenkosten-garage-stellplatz.html, instandhaltungsruecklage-tiefgaragenstellplatz.html, garagenversicherung.html, garagenmieter-zahlt-nicht-raeumung-pfandrecht.html | – |
| 10 | teileigentum-sondernutzungsrecht-garage.html, erbbaurecht-garage-pachtland.html, garagenverordnung-nrw.html, ratgeber-kaufcheckliste.html | – |
| 11 | wallbox-mietgarage-nachruesten.html, blog-eauto-trend.html, ratgeber-skalierung.html, garagenpark-kaufen-investoren.html | – |
| 12 | blog-5-fehler.html, blog-mieter-finden.html, index.html, ueber-uns.html | – |
| 13 | bottrop.html, herne.html, moers.html | 2026-12-22 (neu erstellt) |
| 14 | recklinghausen.html, hamm.html, moenchengladbach.html | 2026-12-22 (neu erstellt) |
| 15 | vorlagen.html, autobestand-deutschland-garagen-nachfrage.html, flaechenknappheit-garagen-wert.html | 2026-12-22 (neu erstellt) |

## Hinweise

- angebote.html: Marktstichprobe (Tabelle „Marktstichprobe“) bei jedem Lauf mit immobilo.de-Suchseiten erneuern oder veraltete Zeilen entfernen; Datum im Titel/Meta mitziehen.
- Stadtseiten-KPIs „Kaufpreis ab“ und „Monatsmiete“ = Einzelgaragen-Zeile der Preistabelle (seit 2026-12-13 einheitlich).

- Ansprache: sitewide „du“ (Entscheidung Fynn, 2026-12-06). Neue Texte immer duzen.
- Rendite-Spalte der Stadtseiten: Brutto-Rendite = mittlere Jahresmiete ÷ mittlerer Kaufpreis der Spanne, gerundet auf 0,5 und ±0,5 Prozentpunkte (gleiche Methode wie CITIES im Garagenwert-Rechner). KPI „Brutto-Rendite“ und Meta-Description zeigen den Einzelgaragen-Wert. Ändert sich Preis oder Miete, Rendite, KPI, Meta, nrw.html-, ruhrgebiet.html- und index.html-Karten mitziehen.

- Seit 2026 sind viele NRW-Städte zu einheitlichen Grundsteuer-Hebesätzen zurückgekehrt (u. a. Voerde 815 %, Wesel 931 %, Dinslaken 998 %, Hünxe 600 %; Quelle: BdSt NRW Juli 2026). Bei Daten-Checks Hebesatz-Angaben auf Stadtseiten und im Grundsteuer-Artikel prüfen.
- Titles/Metas von kaution, mietanpassung, garagenverordnung, nebenkosten wurden am 2026-12-01 geändert – Wirkung erst mit einem Export ab Mitte Januar 2027 bewerten, vorher nicht erneut anfassen.
- Mietstichproben: immosuchmaschine.de/k/<stadt>/garage-mieten und Kleinanzeigen (s-garage-lagerraum/<stadt>/mieten) sind abrufbar; Außenstellplätze von Wohnungsgesellschaften oft nur 15–30 €.
- Preis-Stichproben: immobilo.de (Aggregator) ist per WebFetch abrufbar, ImmoScout24/Immowelt blocken. URL-Muster: immobilo.de/kaufen/garage-stellplatz/tiefgarage/<stadt> bzw. /mieten/garage-stellplatz/<stadt>. Kleine Stichproben – nur grobe Plausibilisierung.
- Marktfaktoren im Garagenwert-Rechner (CITIES in garagenwert-rechner.html) aktualisieren, wenn sich Preise/Mieten einer Stadtseite ändern.

- BauO NRW: Seit 1.9.2026 (GV. NRW. 2026 S. 537) sind Garagen bis insgesamt 50 m² verfahrensfrei (vorher 30 m²). Konsolidierte Fassung: recht.nrw.de/lrgv/gesetz/01092026-landesbauordnung-2018-bauo-nrw-2018/ (per WebFetch abrufbar, lange Seite → offset nutzen).
- Titles/Metas von ratgeber-steuern und ratgeber-finanzierung am 2026-12-20 geändert (Fokus „Garage vermieten Steuern“ bzw. „Kredit für Garage“) – Wirkung frühestens ab Ende Januar 2027 bewerten.
- In .fazit-box keine Links setzen: Linkfarbe ist dort per !important dunkelblau auf dunkelblau, also unsichtbar.
- WebFetch braucht URLs, die vorher in einer WebSearch auftauchten; gesetze-im-internet.de und immobilo.de deshalb immer erst per Suche aufrufen.

- Stadtseiten Bottrop, Herne, Moers, Recklinghausen, Hamm, Mönchengladbach: Kaufpreise sind Richtwerte (mittlere Jahresmiete ÷ 5–7 %), keine Angebotspreise; im Rechner Faktor 16,7. Sobald echte Kaufangebote vorliegen, Tabelle, KPI, nrw.html, ruhrgebiet.html und CITIES nachziehen.
- Pkw-Zahlen (Autobestand-Artikel) jährlich ab Ende Juli mit der neuen Destatis-Meldung aktualisieren.
- Title/Meta von kuendigung-garagenmietvertrag am 2026-12-22 geändert (Fokus Frist & Vorlage) – Wirkung ab Februar 2027 bewerten.
- Neue Vorlagen immer auch in vorlagen.html eintragen.
- Aussagen zur Wertentwicklung: nie „sichergestellt“ oder „garantiert“, immer mit Gegenargumenten.

## Themen-Backlog (Ideen, Reihenfolge ist ein Vorschlag – Search-Console-Daten haben Vorrang)

- Garage als Lagerraum / an Gewerbe vermieten (Umsatzsteuer-Option, Vertrag) – GSC: „garage als lager nutzen“, „garagenvermietung umsatzsteuer“
- Baulast und Grenzgarage: Nachbarzustimmung, 9-Meter-Regel, Abstandsflächen (BauO NRW seit 1.9.2026) – ggf. in garagenverordnung-nrw.html
- Garage an Betriebe vermieten: Umsatzsteuer-Option mit Vorsteuer (Grundrechnung steht in garagen-bauen-und-vermieten.html)
- Untermiete Garage/Stellplatz (GSC: „untermietvertrag stellplatz“ 9, Pos. 31, plus Varianten) → eher mietvertrag-garage-stellplatz.html
- Was darf in der Garage gelagert werden? → eher garagenverordnung-nrw.html ausbauen (GSC Pos. 8–11)
- Carport, Stellplatz oder Garage: Was bringt die beste Rendite?
- Garagenwert ermitteln: Ertragswert, Vergleichswert, Faustformeln
- Garage kaufen ohne Eigenkapital: Was realistisch ist
- Duplex-Parker / Doppelparker als Investment
- Garagenhof-Zufahrt & Miteigentum: Rechte, Kosten, Streitfälle
- Bodenrichtwert verstehen (BORIS.NRW) für Garagenkäufer
- Teilungsversteigerung bei geerbten Garagen: Ablauf und Alternativen
- Verkehrswert Garage ermitteln (GSC: „wert garage ermitteln“ 34, „verkehrswert garage ermitteln“ 29, „verkehrswert garage“ 26, „wertermittlung garage“ 19) → garagenwert-rechner.html um Erklärteil (Vergleichs-/Ertragswert, ImmoWertV-Bewirtschaftungskosten) ausbauen statt neuer Artikel
- mietvertrag-garage-stellplatz.html: viele Vertrags-Queries auf Pos. 40–70 („mietvertrag garage“ 109, „garagenmietvertrag“ 91, „mietvertrag stellplatz“ 44) → Seite weiter ausbauen (Stellplatz-/Tiefgaragen-Varianten, Untermiete)
- Neue Stadtseiten (Wunsch Fynn, 2026-12-22): Radius von Dinslaken aus schrittweise auf fast ganz NRW ausweiten, z. B. Bielefeld und Münster. Keine Großstädte außerhalb NRW. Erst weiterbauen, wenn die 6 Städte vom 22.12. indexiert sind (Coverage-Export prüfen), dann höchstens 2–3 pro Monat und nur mit echten Mietdaten.
- Idee, noch nicht beauftragt: Stellplatz-Atlas NRW (Pkw-Dichte je Stadt, Knappheits-Score)

## Veröffentlichte neue Artikel

| Datum | Datei | Fokus-Keyword |
|---|---|---|
| 2026-12-01 | grundsteuer-garage-stellplatz.html | Grundsteuer Garage / Stellplatz NRW |
| 2026-12-01 | garage-zwangsversteigerung-kaufen.html | Garage Zwangsversteigerung kaufen |
| 2026-12-06 | tiefgaragenstellplatz-kapitalanlage.html | Tiefgaragenstellplatz als Kapitalanlage / Kaufpreis Tiefgaragenstellplatz |
| 2026-12-13 | parkplatz-kaufen-kapitalanlage.html | Parkplatz kaufen (Kapitalanlage), Parkhaus kaufen / Rendite |
| 2026-12-20 | garagen-bauen-und-vermieten.html | Garagen bauen und vermieten, Kredit für Garagenbau, Baugenehmigung Garage NRW 2026 |
| 2026-12-22 | autobestand-deutschland-garagen-nachfrage.html | Autobestand Deutschland, Pkw-Dichte |
| 2026-12-22 | flaechenknappheit-garagen-wert.html | Garage Wertentwicklung / Flächenknappheit |
| 2026-12-22 | vorlagen.html | Vorlagen Garage / Stellplatz kostenlos |

## Lauf-Protokoll

| Datum | Neuer Artikel | Geprüfte Gruppe | Wichtigste Änderungen | Offene Punkte für Fynn |
|---|---|---|---|---|
| 2026-12-01 | grundsteuer-garage-stellplatz.html | 1 | Essen: zweitgrößte (nicht größte) Ruhrgebietsstadt, ~575k EW, „UNESCO-Kulturhauptstadt“ korrigiert; Duisburg ~500k EW, „Meideborn“ entfernt; Ruhrgebiet ~5,1 Mio. EW. Artikel in Sitemap, Ratgeber, Sidebar (alle Seiten), Related (3), Inline-Links (3). | GSC-Ordner in Drive leer; Preise/Mieten Gruppe 1 nicht gegen Portale prüfbar; Essen KPI 5–7 % vs. Tabelle 4,5–6 % uneinheitlich; Hebesätze Essen/Gelsenkirchen 2026 nur als Vorschlag belegt; OVG 14 A 296/26 beobachten. |
| 2026-12-01 (Sonderlauf) | garage-zwangsversteigerung-kaufen.html | 2 | Dortmund ~600k EW, größte Ruhrgebietsstadt; Bochum ~360k, RUB rund 38.000 Studierende (statt 45.000); Gelsenkirchen ~268k; Oberhausen ~214k, Centro nicht „größtes Einkaufszentrum Europas“. Unbelegte „20–30 % unter Marktwert“ und zvg.de → ZVG-Portal korrigiert; FAQ-Notar-Aussage präzisiert. | GSC-Ordner weiter leer; Dortmund-Fazit 5–6 % vs. KPI 4–5 % uneinheitlich; Ansprache uneinheitlich (Grundsteuer/AfA „Sie“, Rest „du“) – Entscheidung nötig. |
| 2026-12-06 | tiefgaragenstellplatz-kapitalanlage.html | 3 | Düsseldorf/Köln: EW, TG-Preise/Mieten, KPIs, Metas, Stand Dez 2026; 2 unbelegte Aussagen entfernt. Titles/Metas neu: garagen-als-kapitalanlage (Pos 8,6, CTR 0,17 %), dortmund (Pos 9,8, CTR 0,66 %), garage-verkaufen (+ neuer Abschnitt „Welchen Preis kannst du verlangen?“). Artikel in Sitemap, Ratgeber, Sidebar (alle 60 Seiten inkl. 404), Related (3), Inline-Links (4). GSC-Export 01.12. (3 Monate) genutzt. | Krefeld/Wuppertal: Rendite-Spalte passt rechnerisch nicht zu Preis-/Mietspannen (z. B. Außenstellplatz 6–13k/40–60 € ≙ 5,5–8 %, Tabelle 4–5 %) – Tabellen neu kalibrieren? Köln Außenstellplatz 20–40k € unbelegt hoch. Ansprache „Sie“ vs. „du“ weiter offen. |
| 2026-12-06 (Nachtrag nach Rückmeldung Fynn) | – | 3 (Rest) | Sitewide „du“ (Grundsteuer, AfA, Versicherung, Einzelstellen in 3 Artikeln). Rendite-Spalten aller 12 Stadtseiten nach einheitlicher Methode neu berechnet, KPIs/Metas/Fazits/Übersichtskarten (nrw, ruhrgebiet, index) angepasst; Erklärzeile unter jeder Preistabelle. Köln: TG-Miete 80–150 €, Außenstellplatz 10–25k €/40–100 € (Plausibilität: unter TG-Niveau; keine Kaufangebote gefunden). Krefeld/Wuppertal EW + Stand Dez 2026. Grundsteuer: Essen 925 % (Rat 27.05.2026, 2027: 897 %), Gelsenkirchen 980 % (Rat 29.06.2026) als beschlossen; OVG-Stand geprüft (Termin aufgehoben, kein neuer Termin). | Köln-Außenstellplatz bei nächster Gelegenheit mit echten Kaufangeboten prüfen; Essen 2027 (897 %) offiziell bestätigen, sobald Satzung veröffentlicht. |
| 2026-12-13 | parkplatz-kaufen-kapitalanlage.html | 4 | Mülheim: EW ~173k, Mieten Außen 25–55 €/Garage 70–100 €/TG 70–110 € (Stichprobe Dez 2026), Rendite 6–7 %, Ruhrgebiet-Übersicht + Garagenwert-Rechner (85 €, Faktor 15,2) nachgezogen, Stand Dez 2026. Dinslaken ~67k EW. Hünxe ~13.700 EW. Anbieter-Vergleich: „AfA bis 5 %“ → 2–3 % linear mit Fußnote. Titles/Metas Wuppertal + Duisburg (Pos. ~9, CTR 1,2–1,6 %) nach Dortmund-Muster. Artikel in Sitemap, Ratgeber, Sidebar (alle 61 Seiten), Related (4), Inline-Links (3). GSC-Export 01.12. (3 Monate) genutzt. | Anbieter-Vergleich: Einstieg SPEICHER-BOX laut Website inzwischen ab 14.500 €, Investor-Standorte (Eschweiler, Dorsten, Bielefeld, Erfurt, Leipzig) weichen ab; personelle/Standort-Überschneidungen zwischen SPEICHER-BOX und BOX!T – Seite inhaltlich überarbeiten? angebote.html: Inserate von Aug 2026, Links nicht prüfbar (immowelt blockt). Dinslaken: Garagenmieten laut Kleinanzeigen eher 90–120 € (Tabelle 60–100 €), Wohnungs-/Hauspreise unbelegt. |
| 2026-12-13 (Nachtrag auf Wunsch Fynn) | – | Audit sitewide | anbieter-vergleich.html neu als Ratgeber „Self-Storage-Investment prüfen“ (Faktenvergleich mit Quellen, keine Punktwertungen, Rechenbeispiel, Prüfliste). angebote.html neu als Such-Hub für 15 Städte + datierte Marktstichprobe (immobilo, Nov/Dez 2026). Gründlicher Audit aller Seiten (5 parallele Prüfer): u. a. WEG-Reform 2020 (Stellplätze = Räume) in Teileigentum-Seite, ErbbauRG-Links/§ 27/§ 32, Zweckentfremdung → § 7 StellplatzVO NRW, § 580a Abs. 2, Textform §§ 550/578, Preisklauselgesetz bei Indexmiete, § 556a Abs. 3, falsches BGH-Az. entfernt, unbelegtes OLG-Urteil entfernt, Wallbox-Förderung (Bundesprogramm beendet, progres.nrw), Garagenrabatt 1 % statt 5 %, FAQ (25.000 €-Grenze, AfA 2/3 %, kein Schlosstausch), Kreditzinsen (Bundesbank Okt. 2026), Finanzierungsrechner-Bug (Gesamtkosten doppelt, EK-Rendite), Rechner-Defaults (9,4 % NK, 106 € Rücklage), Fallstudie Notarkosten (343 € → 7,0 %), Stadt-KPIs einheitlich = Einzelgarage, Dinslaken (A59, RE-Linien, Mietreihe miet-check, Immopreise immoportal), Startseite (Ticker nur eigene Städte, +10 weitere), CSS-Quote-Bug in nrw.html/blog.html. | Datenschutzerklärung: nennt kein AdSense, keine Einwilligung/CMP, veraltete Google-Fonts- und Hosting-Angaben, Unsplash fehlt – rechtlich prüfen lassen. Köln TG-Preisspanne (Angebote 9.900–69.000 €) ggf. erweitern. Marktstichprobe auf angebote.html in den Wochenläufen erneuern. |
| 2026-12-20 | garagen-bauen-und-vermieten.html | 5 | Neue 50-m²-Regel der BauO NRW (seit 1.9.2026) im neuen Artikel und als Abschnitt in garagenverordnung-nrw.html. Steuern: § 19 Abs. 2/3, § 18 UStG, Abschnitt Verzicht. AfA: Abschnitt Nutzungsdauer (§ 7 EStG vs. ImmoWertV, AfA-Tabelle 19/9 Jahre, BFH IX R 26/04). Finanzierung: Abschnitt Kredit für Garagenbau, Title/Meta neu. Steuern: Title/Meta neu. Marktstichprobe angebote.html: 2 Zeilen ergänzt (Dortmund Phoenix-See, Xanten). CSS-Fehler behoben: Hinweisboxen und CTAs auf 9 Hub-Seiten ohne Innenabstand (?v=20261220); AdSense-Slot auf ratgeber-steuern.html aus der Warnbox geholt. Artikel in Sitemap, Ratgeber, Sidebar (alle 62 Seiten), Related (4), Inline-Links (5). GSC-Export 01.12. (3 Monate) genutzt; Coverage-Export 07.12.: 49 Seiten indexiert, 7 nicht, keine echten Fehler. | Neuer GSC-Export ab Mitte Januar nötig. Baukosten im neuen Artikel stammen von Preisportalen, Reihengaragen-Preis Stand 2024 – echte Anbieterangebote wären besser. Datenschutzerklärung weiter offen. Marktstichprobe: Duisburg aktuell ohne Treffer, Moers-Zeilen nicht erneut geprüft. |
| 2026-12-22 (Wunschliste Fynn) | 2 Artikel, Vorlagen-Center, 6 Städte | – | Neu: 6 Stadtseiten (Mieten aus Stichproben Immosuchmaschine/Immowelt/Immobilo, Hebesätze BdSt NRW Juli 2026, Hamm laut Satzung), Kündigungsvorlage DOCX/PDF, Karte/Rechner/Angebote/NRW auf 21 Städte erweitert, Sidebar-Gruppe „Markt & Trends“, Score-Box-Innenabstand, ?v=20261222a. | Kaufangebote für 4 der 6 Städte fehlen. Hebesatz Herne/Mönchengladbach/Moers/Recklinghausen nur aus BdSt-Tabelle. Nächster Sonntagslauf: wegen der vielen neuen Seiten keinen neuen Artikel schreiben, nur Datencheck Gruppe 6. |
