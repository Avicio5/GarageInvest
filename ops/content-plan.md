# Content-Plan garagenkapital.de (intern, nicht öffentlich)

Diese Datei steuert die wöchentliche Routine. Über `_redirects` ist `/ops/*` öffentlich gesperrt (404).
Die Routine liest sie zu Beginn jedes Laufs und schreibt sie am Ende fort.

## Daten-Check-Rotation (pro Lauf die nächste offene Gruppe, danach von vorn)

| Gruppe | Seiten | Zuletzt geprüft |
|---|---|---|
| 1 | nrw.html, ruhrgebiet.html, essen.html, duisburg.html | 2026-12-01 (Einwohner/Fakten korrigiert; Kaufpreise/Mieten nicht verifizierbar, Portale blocken Abruf) |
| 2 | dortmund.html, bochum.html, gelsenkirchen.html, oberhausen.html | 2026-12-01 (Einwohner IT.NRW, RUB-Studierende, Centro korrigiert; Preise/Mieten nicht verifizierbar) |
| 3 | duesseldorf.html, koeln.html, krefeld.html, wuppertal.html | – |
| 4 | muelheim.html, dinslaken.html, voerde.html, wesel.html, huenxe.html, angebote.html, anbieter-vergleich.html | – |
| 5 | ratgeber-steuern.html, abschreibung-garage-stellplatz.html, garage-verkaufen.html, faq.html | – |
| 6 | ratgeber-finanzierung.html, garagen-finanzieren-hebeleffekt.html, finanzierungsrechner.html, garage-vs-etf.html | – |
| 7 | garagen-als-kapitalanlage.html, ratgeber-einsteiger.html, fallstudie-garage-8000-euro-nrw.html, garagen-renditerechner.html, garagenwert-rechner.html | – |
| 8 | mietvertrag-garage-stellplatz.html, kaution-garage-stellplatz.html, mietanpassung-mieterhoehung-garage.html, kuendigung-garagenmietvertrag.html | – |
| 9 | nebenkosten-garage-stellplatz.html, instandhaltungsruecklage-tiefgaragenstellplatz.html, garagenversicherung.html, garagenmieter-zahlt-nicht-raeumung-pfandrecht.html | – |
| 10 | teileigentum-sondernutzungsrecht-garage.html, erbbaurecht-garage-pachtland.html, garagenverordnung-nrw.html, ratgeber-kaufcheckliste.html | – |
| 11 | wallbox-mietgarage-nachruesten.html, blog-eauto-trend.html, ratgeber-skalierung.html, garagenpark-kaufen-investoren.html | – |
| 12 | blog-5-fehler.html, blog-mieter-finden.html, index.html, ueber-uns.html | – |

## Hinweise

- Seit 2026 sind viele NRW-Städte zu einheitlichen Grundsteuer-Hebesätzen zurückgekehrt (u. a. Voerde 815 %, Wesel 931 %, Dinslaken 998 %, Hünxe 600 %; Quelle: BdSt NRW Juli 2026). Bei Daten-Checks Hebesatz-Angaben auf Stadtseiten und im Grundsteuer-Artikel prüfen.
- Marktfaktoren im Garagenwert-Rechner (CITIES in garagenwert-rechner.html) aktualisieren, wenn sich Preise/Mieten einer Stadtseite ändern.

## Themen-Backlog (Ideen, Reihenfolge ist ein Vorschlag – Search-Console-Daten haben Vorrang)

- Tiefgaragenstellplatz kaufen: Worauf achten? (Teilungserklärung, Hausgeld, Rücklage)
- Garage als Lagerraum / an Gewerbe vermieten (Umsatzsteuer-Option, Vertrag)
- Carport, Stellplatz oder Garage: Was bringt die beste Rendite?
- Garagenwert ermitteln: Ertragswert, Vergleichswert, Faustformeln
- Garage kaufen ohne Eigenkapital: Was realistisch ist
- Duplex-Parker / Doppelparker als Investment
- Tiefgaragenstellplatz ohne Wohnung kaufen: Grundsteuer, Hausgeld, Vermietung an Externe
- Garagenhof-Zufahrt & Miteigentum: Rechte, Kosten, Streitfälle
- Bodenrichtwert verstehen (BORIS.NRW) für Garagenkäufer
- Teilungsversteigerung bei geerbten Garagen: Ablauf und Alternativen
- Neue Stadtseiten am Niederrhein / im Ruhrgebiet: Oberhausen-Umland, Moers, Bottrop, Herne, Recklinghausen, Hamm

## Veröffentlichte neue Artikel

| Datum | Datei | Fokus-Keyword |
|---|---|---|
| 2026-12-01 | grundsteuer-garage-stellplatz.html | Grundsteuer Garage / Stellplatz NRW |
| 2026-12-01 | garage-zwangsversteigerung-kaufen.html | Garage Zwangsversteigerung kaufen |

## Lauf-Protokoll

| Datum | Neuer Artikel | Geprüfte Gruppe | Wichtigste Änderungen | Offene Punkte für Fynn |
|---|---|---|---|---|
| 2026-12-01 | grundsteuer-garage-stellplatz.html | 1 | Essen: zweitgrößte (nicht größte) Ruhrgebietsstadt, ~575k EW, „UNESCO-Kulturhauptstadt“ korrigiert; Duisburg ~500k EW, „Meideborn“ entfernt; Ruhrgebiet ~5,1 Mio. EW. Artikel in Sitemap, Ratgeber, Sidebar (alle Seiten), Related (3), Inline-Links (3). | GSC-Ordner in Drive leer; Preise/Mieten Gruppe 1 nicht gegen Portale prüfbar; Essen KPI 5–7 % vs. Tabelle 4,5–6 % uneinheitlich; Hebesätze Essen/Gelsenkirchen 2026 nur als Vorschlag belegt; OVG 14 A 296/26 beobachten. |
| 2026-12-01 (Sonderlauf) | garage-zwangsversteigerung-kaufen.html | 2 | Dortmund ~600k EW, größte Ruhrgebietsstadt; Bochum ~360k, RUB rund 38.000 Studierende (statt 45.000); Gelsenkirchen ~268k; Oberhausen ~214k, Centro nicht „größtes Einkaufszentrum Europas“. Unbelegte „20–30 % unter Marktwert“ und zvg.de → ZVG-Portal korrigiert; FAQ-Notar-Aussage präzisiert. | GSC-Ordner weiter leer; Dortmund-Fazit 5–6 % vs. KPI 4–5 % uneinheitlich; Ansprache uneinheitlich (Grundsteuer/AfA „Sie“, Rest „du“) – Entscheidung nötig. |
