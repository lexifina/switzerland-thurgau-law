# Thurgau: law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Thurgau, Switzerland, which global-law reads at `switzerland/thurgau/acts/`.

The law of the canton of Thurgau (Kanton Thurgau, Switzerland) as a git history: one file per article for the initial history and whole-text files for the current-text additions, one commit per amending act on the day it took effect, and the amending act as the commit's author. `git blame` names the act behind every paragraph; `git log` lists every change to an article; checking out a date gives the text in force that day.

It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law), which places it at `ch-tg/`. The federal law is in [lexifina/switzerland-law](https://github.com/lexifina/switzerland-law).

Most texts are in German, the canton's official language. RB 672.522 and RB 672.524 are official French texts. Each text is retained in the language and wording the canton publishes.

## What this repository holds

460 acts with 1,059 versions: the existing 314-act history and 146 additional current-text acts from the RB. The additions include decrees, decisions, church law, intercantonal agreements and other continuing rules, each labelled oldest version available with one source-dated consolidated text. The additions use one whole-text file per act and separate textual annex-page files where applicable. RB 672.528, a reference index without the operative declarations, is excluded. This count measures represented acts, not complete current coverage: the original history still has known missing current versions and annexes, and the normative diagrams in RB 700.2 are outside this text record.

| Folder | Act | Versions | History |
| --- | --- | ---: | --- |
| `1/101-kv/` | Verfassung des Kantons Thurgau (RB 101) | 4 | oldest version available, then each consolidated version: 1 January 2012 to 15 June 2026 |
| `1/131-1-gemg/` | Gesetz über die Gemeinden (RB 131.1) | 5 | oldest version available, then each consolidated version: 1 January 2011 to 1 June 2022; current textual annex included |
| `1/141-1-kbug/` | Gesetz über das Kantons- und Gemeindebürgerrecht (RB 141.1) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2018 |
| `1/142-15-erg/` | Gesetz über das Einwohnerregister sowie kantonale Register (RB 142.15) | 2 | as enacted, then each consolidated version: 1 August 2009 to 1 August 2013 |
| `1/161-1-stwg/` | Gesetz über das Stimm- und Wahlrecht (RB 161.1) | 2 | oldest version available, then each consolidated version: 1 September 2011 to 1 August 2014 |
| `1/162/` | Gesetz über die Ausübung des Petitionsrechtes (RB 162) | 1 | as enacted, 1 January 1990 |
| `1/170-1-vrg/` | Gesetz über die Verwaltungsrechtspflege (RB 170.1) | 7 | oldest version available, then each consolidated version: 1 January 2011 to 1 June 2024 |
| `1/170-3-verantwortlichkeitsgesetz/` | Gesetz über die Verantwortlichkeit (RB 170.3) | 3 | oldest version available, then each consolidated version: 1 June 2004 to 1 October 2025 |
| `1/170-5/` | Gesetz über die öffentlichen Bekanntmachungen (RB 170.5) | 1 | one version (the oldest available), 1 January 1991 |
| `1/170-6-offentlichkeitsgesetz-offg/` | Gesetz über das Öffentlichkeitsprinzip (RB 170.6) | 1 | as enacted, 1 June 2022 |
| `1/170-7-tg-dsg/` | Gesetz über den Datenschutz (RB 170.7) | 3 | oldest version available, then each consolidated version: 1 July 2012 to 1 June 2022 |
| `1/170-8-statg/` | Gesetz über die öffentliche Statistik (RB 170.8) | 1 | as enacted, 1 January 2022 |
| `1/176-1-anwg/` | Anwaltsgesetz (RB 176.1) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2022 |
| `1/186-1/` | Gesetz über kirchliche Paritätsverhältnisse und Verträge (RB 186.1) | 1 | as enacted, 1 July 2000 |
| `1/188-22-lkg/` | Gesetz der Katholischen Synode über die Katholische Landeskirche des Kantons Thurgau (RB 188.22) | 2 | as enacted, then each consolidated version: 14 March 1970 to 1 January 2022; current textual annex included |
| `1/188-23-kgg/` | Gesetz der Katholischen Synode über die katholischen Kirchgemeinden des Kantons Thurgau (RB 188.23) | 3 | as enacted, then each consolidated version: 1 March 1997 to 1 January 2026 |
| `1/188-25-fagkl/` | Finanzausgleichsgesetz der Katholischen Landeskirche Thurgau (RB 188.25) | 1 | one version (the oldest available), 1 January 2024 |
| `2/210-1-eg-zgb/` | Einführungsgesetz zum Schweizerischen Zivilgesetzbuch (RB 210.1) | 13 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2028 |
| `2/211-415-tg-bewg/` | Gesetz über den Erwerb von Grundstücken durch Personen im Ausland (RB 211.415) | 1 | one version (the oldest available), 19 November 1997 |
| `2/211-441-tg-geoig/` | Gesetz über Geoinformation (RB 211.441) | 1 | as enacted, 1 January 2012 |
| `2/271-1-zsrg/` | Gesetz über die Zivil- und Strafrechtspflege (RB 271.1) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 October 2025 |
| `3/311-1-eg-stgb/` | Einführungsgesetz zum Schweizerischen Strafrecht (RB 311.1) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2022 |
| `4/411-11-vg/` | Gesetz über die Volksschule (RB 411.11) | 5 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2024 |
| `4/411-61-beitragsgesetz/` | Gesetz über Beitragsleistungen an die Schulgemeinden (RB 411.61) | 3 | as enacted, then each consolidated version: 1 January 2011 to 1 January 2020 |
| `4/413-11-gbm/` | Gesetz über die Berufsbildung und die Mittelschulen (Sekundarstufe II) (RB 413.11) | 2 | oldest version available, then each consolidated version: 1 January 2009 to 1 January 2018 |
| `4/414-2-tertiarbildungsgesetz/` | Gesetz über die tertiäre Bildung (RB 414.2) | 2 | oldest version available, then each consolidated version: 1 January 2009 to 1 May 2015 |
| `4/415-1-sportforderungsgesetz/` | Gesetz über die Förderung von Sport und Bewegung (RB 415.1) | 1 | as enacted, 1 June 2012 |
| `4/416-1-stipendiengesetz-stipg/` | Gesetz über Ausbildungsbeiträge (RB 416.1) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 August 2013 |
| `4/432-10-archivg/` | Gesetz über Aktenführung und Archivierung (RB 432.10) | 2 | as enacted, then each consolidated version: 1 January 2021 to 1 June 2022 |
| `4/442-1-kulturg/` | Gesetz über die Kulturförderung und die Kulturpflege (RB 442.1) | 2 | as enacted, then each consolidated version: 1 January 1994 to 1 January 2017 |
| `4/450-1-tg-nhg/` | Gesetz zum Schutz und zur Pflege der Natur und der Heimat (RB 450.1) | 3 | oldest version available, then each consolidated version: 1 January 2008 to 1 July 2023 |
| `5/520-1-eg-bzg/` | Einführungsgesetz zur Bundesgesetzgebung über den Zivilschutz (RB 520.1) | 1 | one version (the oldest available), 1 September 2005 |
| `5/530-1/` | Gesetz über die Bewältigung von ausserordentlichen Lagen (RB 530.1) | 1 | as enacted, 1 September 2005 |
| `5/551-1-polg/` | Polizeigesetz (RB 551.1) | 3 | as enacted, then each consolidated version: 1 July 2012 to 1 June 2024 |
| `5/554-11-log/` | Gesetz über die Ladenöffnungszeiten (RB 554.11) | 1 | one version (the oldest available), 1 January 2009 |
| `5/554-51-gastg/` | Gastgewerbe- und Alkoholhandelsgesetz (RB 554.51) | 2 | oldest version available, then each consolidated version: 1 January 2003 to 1 January 2024 |
| `6/611-1-fhg/` | Finanzhaushaltsgesetz (RB 611.1) | 2 | as enacted, then each consolidated version: 1 January 2012 to 1 January 2024 |
| `6/613-1-fag/` | Gesetz über den Finanzausgleich der Politischen Gemeinden (RB 613.1) | 2 | oldest version available, then each consolidated version: 1 January 2014 to 1 January 2019 |
| `6/632-1-ggg/` | Gesetz über die Gebühren und Gemengsteuern der Grundbuchämter und Notariate (RB 632.1) | 2 | oldest version available, then each consolidated version: 1 January 2003 to 1 January 2016 |
| `6/640-1-stg/` | Steuergesetz (RB 640.1) | 12 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2029; separate PDF annex remains outside this text record |
| `6/641-2-hundeg/` | Hundegesetz (RB 641.2) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 May 2025 |
| `6/641-8-eschg/` | Gesetz über die Erbschafts- und Schenkungssteuer (RB 641.8) | 1 | one version (the oldest available), 1 January 2013 |
| `6/690/` | Gesetz über das Salzregal (RB 690) | 1 | as enacted, 1 October 1975 |
| `7/700-pbg/` | Planungs- und Baugesetz (RB 700) | 7 | as enacted, then each consolidated version: 1 January 2013 to 1 November 2026 |
| `7/708-1-feuerschutzgesetz-fsg/` | Gesetz über den Feuerschutz (RB 708.1) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2021 |
| `7/710-tg-entg/` | Gesetz über die Enteignung (RB 710) | 1 | one version (the oldest available), 1 June 2004 |
| `7/720-1-gob/` | Gesetz über das öffentliche Beschaffungswesen (RB 720.1) | 1 | as enacted, 1 April 2022 |
| `7/721-1-wbsng/` | Gesetz über den Wasserbau und den Schutz vor gravitativen Naturgefahren (RB 721.1) | 3 | oldest version available, then each consolidated version: 1 January 2008 to 1 March 2019 |
| `7/721-3/` | Gesetz über die öffentliche Zugänglichkeit der Ufer (RB 721.3) | 1 | one version (the oldest available), 1 January 1993 |
| `7/721-8-wng/` | Wassernutzungsgesetz (RB 721.8) | 7 | oldest version available, then each consolidated version: 1 January 2013 to 1 November 2026 |
| `7/723-1-ung/` | Gesetz über die Nutzung des Untergrundes (RB 723.1) | 3 | as enacted, then each consolidated version: 1 April 2016 to 1 November 2026 |
| `7/725-1-strwg/` | Gesetz über Strassen und Wege (RB 725.1) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 July 2023; textual annex pages included; figure pages deferred |
| `7/731-1-eng/` | Gesetz über die Energienutzung (RB 731.1) | 5 | oldest version available, then each consolidated version: 1 January 2013 to 19 June 2023 |
| `7/734-1/` | Einführungsgesetz zum Bundesgesetz über die Stromversorgung (RB 734.1) | 2 | as enacted, then each consolidated version: 1 July 2010 to 1 June 2024 |
| `7/741-1-svag/` | Gesetz über die Strassenverkehrsabgaben (RB 741.1) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 July 2023 |
| `7/742-1-fovg/` | Gesetz über die Förderung des öffentlichen Verkehrs (RB 742.1) | 2 | oldest version available, then each consolidated version: 1 January 2002 to 1 January 2016 |
| `7/747-2/` | Gesetz über die Wasserfahrzeugsteuer (RB 747.2) | 1 | one version (the oldest available), 1 January 2000 |
| `8/810-1-gg/` | Gesundheitsgesetz (RB 810.1) | 6 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2026 |
| `8/812-4-gta/` | Gesetz über Plakatwerbung und Jugendschutz für Tabak und Alkohol (RB 812.4) | 2 | as enacted, then each consolidated version: 1 January 2007 to 1 January 2023 |
| `8/812-7-gsbm/` | Gesetz über den Solidaritätsbeitrag für Betroffene von Medikamententests (RB 812.7) | 1 | as enacted, 1 January 2025 |
| `8/814-04-abfallgesetz/` | Gesetz über die Abfallbewirtschaftung (RB 814.04) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2025 |
| `8/814-20-eg-gschg/` | Einführungsgesetz zum Bundesgesetz über den Schutz der Gewässer (RB 814.20) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 June 2024 |
| `8/819-1-vetg/` | Gesetz über das Veterinärwesen (RB 819.1) | 1 | as enacted, 1 April 2022 |
| `8/822-9-rtg/` | Ruhetagsgesetz (RB 822.9) | 2 | oldest version available, then each consolidated version: 1 January 2003 to 1 January 2026 |
| `8/831-1-eg-ahvg-ivg/` | Einführungsgesetz zu den Bundesgesetzen über die Alters- und Hinterlassenenversicherung und über die Invalidenversicherung (RB 831.1) | 2 | oldest version available, then each consolidated version: 1 January 2008 to 1 January 2014 |
| `8/831-2-eg-ahvg-ivg/` | Einführungsgesetz zu den Bundesgesetzen über die Alters- und Hinterlassenenversicherung und über die Invalidenversicherung (RB 831.2) | 1 | as enacted, 1 May 2026 |
| `8/831-3/` | Gesetz über Ergänzungsleistungen zur Alters-, Hinterlassenen- und Invalidenversicherung (RB 831.3) | 1 | as enacted, 1 January 2008 |
| `8/832-1-tg-kvg/` | Krankenversicherungsgesetz (RB 832.1) | 7 | oldest version available, then each consolidated version: 1 January 2012 to 1 February 2026 |
| `8/836-1-familienzulagengesetz-tg-famzg/` | Gesetz über die Familienzulagen (RB 836.1) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2021 |
| `8/836-4-alig/` | Gesetz über die Inkassohilfe für familienrechtliche Unterhaltsbeiträge und die Bevorschussung von Kinderalimenten (RB 836.4) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2022 |
| `8/837-1-masg/` | Gesetz über Massnahmen gegen die Arbeitslosigkeit und zur Standortförderung (RB 837.1) | 2 | oldest version available, then each consolidated version: 1 January 2008 to 1 April 2026 |
| `8/842-1/` | Gesetz über Massnahmen zur Förderung des Wohnungsbaues (RB 842.1) | 1 | one version (the oldest available), 1 January 1973 |
| `8/850-1-shg/` | Sozialhilfegesetz (RB 850.1) | 6 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2027 |
| `8/850-2-flembg/` | Gesetz über die Finanzierung von Leistungen für erwachsene Menschen mit Behinderung (RB 850.2) | 1 | as enacted, 1 January 2025 |
| `8/861-1/` | Gesetz über die familienergänzende Kinderbetreuung (RB 861.1) | 1 | as enacted, 1 January 2005 |
| `9/910-1/` | Landwirtschaftsgesetz (RB 910.1) | 2 | oldest version available, then each consolidated version: 1 January 2008 to 1 January 2016 |
| `9/913-1/` | Gesetz über Flur und Garten (RB 913.1) | 2 | oldest version available, then each consolidated version: 1 May 2001 to 1 June 2015 |
| `9/913-2-meliorationsgesetz-melg/` | Gesetz über Bodenverbesserungen und landwirtschaftliche Hochbauten (RB 913.2) | 2 | oldest version available, then each consolidated version: 1 April 2002 to 1 January 2013 |
| `9/921-1-waldg/` | Waldgesetz (RB 921.1) | 3 | oldest version available, then each consolidated version: 1 April 2012 to 1 January 2026 |
| `9/922-1-jg/` | Gesetz über die Jagd und den Schutz wildlebender Säugetiere und Vögel (RB 922.1) | 4 | as enacted, then each consolidated version: 1 January 1993 to 1 April 2023 |
| `9/923-1-fig/` | Fischereigesetz (RB 923.1) | 2 | oldest version available, then each consolidated version: 1 April 2002 to 1 January 2023 |
| `9/935-1-lsg/` | Gesetz über den Lotterie- und Sportfonds (RB 935.1) | 1 | as enacted, 1 January 2021 |
| `9/935-2-ksg/` | Kleinspielgesetz (RB 935.2) | 1 | as enacted, 1 January 2021 |
| `9/951-1-tkb-g/` | Gesetz über die Thurgauer Kantonalbank (RB 951.1) | 2 | oldest version available, then each consolidated version: 1 October 2011 to 1 October 2013 |
| `9/954-1-ekt-g/` | Gesetz über das Elektrizitätswerk des Kantons Thurgau (RB 954.1) | 1 | as enacted, 1 January 2001 |
| `9/956-1-gebaudeversicherungsgesetz-gebg/` | Gesetz über die Gebäudeversicherung (RB 956.1) | 2 | oldest version available, then each consolidated version: 1 January 2003 to 1 January 2021 |
| `1/112-11-hzv/` | Verordnung des Regierungsrates über die Hoheitszeichen (RB 112.11) | 1 | as enacted, 1 June 2019 |
| `1/131-21/` | Verordnung über das Rechnungswesen der Gemeinden (RB 131.21) | 2 | as enacted, then each consolidated version: 1 June 2013 to 1 May 2023; current textual annex included |
| `1/141-11-kbuv/` | Verordnung des Regierungsrates zum Gesetz über das Kantons- und Gemeindebürgerrecht (RB 141.11) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2018 |
| `1/142-151-erv/` | Einwohnerregisterverordnung (RB 142.151) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2024; current textual annex included |
| `1/142-211/` | Verordnung des Regierungsrates zum Ausländer- und Integrationsgesetz, zum Freizügigkeitsabkommen und zum Asylgesetz (RB 142.211) | 5 | as enacted, then each consolidated version: 1 October 2009 to 1 January 2022 |
| `1/143-2/` | Verordnung des Regierungsrates über den Vollzug der Bundesgesetzgebung über die Ausweise für Schweizer Staatsangehörige (RB 143.2) | 2 | oldest version available, then each consolidated version: 1 March 2012 to 1 January 2020 |
| `1/161-11-stwv/` | Verordnung über das Stimm- und Wahlrecht (RB 161.11) | 3 | oldest version available, then each consolidated version: 1 September 2011 to 1 August 2025 |
| `1/170-15-ubermittlungsverordnung-veu/` | Verordnung des Regierungsrates betreffend die elektronische Übermittlung im Rahmen von Verwaltungs-, Zivil-, Straf- sowie Schuldbetreibungs- und Konkursverfahren (RB 170.15) | 2 | as enacted, then each consolidated version: 1 July 2015 to 28 March 2026 |
| `1/170-21-tg-vlv/` | Verordnung des Regierungsrates über das Vernehmlassungsverfahren (RB 170.21) | 1 | as enacted, 1 April 2017 |
| `1/170-51/` | Verordnung des Regierungsrates über Abgabe und Bezug des Thurgauer Rechtsbuches und des Amtsblattes des Kantons Thurgau (RB 170.51) | 1 | as enacted, 1 January 1992 |
| `1/170-71-datenschutzverordnung-tg-dsv/` | Verordnung des Regierungsrates über den Datenschutz (RB 170.71) | 2 | as enacted, then each consolidated version: 5 December 2008 to 1 March 2013 |
| `1/171-12/` | Reglement des Grossen Rates über das Begnadigungsverfahren (RB 171.12) | 1 | as enacted, 28 May 2008 |
| `1/172-1-grr/` | Geschäftsreglement des Regierungsrates (RB 172.1) | 7 | oldest version available, then each consolidated version: 1 January 2013 to 1 July 2025; current textual annexes included |
| `1/172-31-itv/` | Informatikverordnung (RB 172.31) | 5 | oldest version available, then each consolidated version: 1 January 2010 to 1 January 2025 |
| `1/172-33/` | Reglement des Regierungsrates für das Personalamt (RB 172.33) | 1 | one version (the oldest available), 1 June 2004 |
| `1/173-12/` | Verordnung über die personelle Organisation der Bezirksgerichte (RB 173.12) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2024 |
| `1/173-21-vvog/` | Verordnung des Verwaltungsgerichts über die Organisation und den Geschäftsgang (RB 173.21) | 2 | as enacted, then each consolidated version: 1 January 2013 to 4 May 2024 |
| `1/173-31/` | Verordnung des Verwaltungsgerichts über die Organisation und den Geschäftsgang der Rekurskommission (RB 173.31) | 1 | as enacted, 1 January 2013 |
| `1/176-11-anwv/` | Anwaltsverordnung (RB 176.11) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2025 |
| `1/176-61/` | Verordnung des Verwaltungsgerichtes über den Anwaltstarif für Streitigkeiten vor dem Verwaltungsgericht, dem Versicherungsgericht, der Enteignungskommission und den Rekurskommissionen (RB 176.61) | 1 | as enacted, 1 October 2009 |
| `1/177-22-besoldungsverordnung-besvo/` | Verordnung des Grossen Rates über die Besoldung des Staatspersonals (RB 177.22) | 7 | oldest version available, then each consolidated version: 30 June 2012 to 1 October 2025; current textual annex included |
| `1/177-41-pensionskassenverordnung-pkvo/` | Verordnung des Grossen Rates über die berufliche Vorsorge des Staatspersonals und der Lehrpersonen (RB 177.41) | 3 | as enacted, then each consolidated version: 1 January 2006 to 1 January 2020 |
| `1/177-42-pkr/` | Pensionskassenreglement (RB 177.42) | 14 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2026; current textual annex included |
| `1/177-112-rsv/` | Rechtsstellungsverordnung (RB 177.112) | 10 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2025 |
| `1/177-223-rrv-besvo/` | Verordnung des Regierungsrates zur Besoldungsverordnung (RB 177.223) | 16 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2026; current textual annex included |
| `1/177-250-lbv/` | Verordnung des Grossen Rates über die Besoldung der Lehrpersonen (RB 177.250) | 3 | oldest version available, then each consolidated version: 1 January 2006 to 1 January 2024 |
| `1/186-11/` | Verordnung des Regierungsrates zum Gesetz über kirchliche Paritätsverhältnisse und Verträge (RB 186.11) | 1 | as enacted, 1 October 2005 |
| `1/187-13-rechtspflegeverordnung/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Rechtspflege der Thurgauischen Landeskirche (RB 187.13) | 4 | oldest version available, then each consolidated version: 1 June 2004 to 1 January 2023 |
| `1/187-14/` | Geschäftsreglement der Evangelischen Synode des Kantons Thurgau (RB 187.14) | 3 | oldest version available, then each consolidated version: 1 September 2006 to 1 August 2025 |
| `1/187-22/` | Besoldungsverordnung der Evangelischen Synode des Kantons Thurgau (RB 187.22) | 6 | oldest version available, then each consolidated version: 1 January 2006 to 1 January 2026; current textual annex included |
| `1/187-23/` | Verordnung der Evangelischen Synode des Kantons Thurgau zur Rechtsstellung der ordinierten Amtspersonen (RB 187.23) | 3 | oldest version available, then each consolidated version: 1 January 2020 to 1 January 2026 |
| `1/187-24/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau zur Gottesdienstleitung durch Laien (RB 187.24) | 2 | as enacted, then each consolidated version: 1 April 2002 to 1 June 2016 |
| `1/187-25/` | Verordnung über die Amtsübergabe bei Pfarrwechseln (RB 187.25) | 2 | as enacted, then each consolidated version: 1 January 1980 to 1 May 2019 |
| `1/187-27/` | Verordnung der Evangelischen Synode des Kantons Thurgau betreffend die berufliche Vorsorge für die Arbeitnehmerinnen und Arbeitnehmer der Evangelischen Kirchgemeinden und der Evangelischen Landeskirche (RB 187.27) | 3 | as enacted, then each consolidated version: 1 January 1995 to 1 January 2020 |
| `1/187-28/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau über die Bestätigungswahl der ordinierten Amtsträger und Amtsträgerinnen (RB 187.28) | 1 | as enacted, 1 June 2004 |
| `1/187-29-stipendienreglement/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Ausrichtung von kirchlichen Ausbildungsbeiträgen (RB 187.29) | 2 | as enacted, then each consolidated version: 1 January 1992 to 1 September 2015 |
| `1/187-122/` | Verordnung der Evangelischen Synode des Kantons Thurgau «Kirche, Kind und Jugend» (RB 187.122) | 2 | oldest version available, then each consolidated version: 1 August 2013 to 1 August 2025 |
| `1/187-124/` | Verordnung der Evangelischen Synode des Kantons Thurgau über Visitationen (RB 187.124) | 2 | as enacted, then each consolidated version: 1 January 1973 to 1 August 2014 |
| `1/187-131/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Organisation der Aufsichtskommission der Kirchgemeinde (RB 187.131) | 1 | as enacted, 1 June 2004 |
| `1/187-132/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Aufgaben und die Tätigkeit der Ombudsstelle (RB 187.132) | 2 | as enacted, then each consolidated version: 1 August 2014 to 1 June 2021 |
| `1/187-141/` | Geschäftsreglement des Evangelischen Kirchenrates des Kantons Thurgau (RB 187.141) | 2 | as enacted, then each consolidated version: 1 June 2008 to 1 January 2023; current textual annex included |
| `1/187-143-entschadigungsverordnung/` | Verordnung der Synode über Entschädigungen in der Evangelischen Landeskirche des Kantons Thurgau (RB 187.143) | 6 | as enacted, then each consolidated version: 1 January 2013 to 1 January 2024 |
| `1/187-144/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Abgeltung von kirchlichen Diensten zwischen Kirchgemeinden (RB 187.144) | 2 | as enacted, then each consolidated version: 1 April 2002 to 1 August 2016 |
| `1/187-151/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Einteilung der Dekanatskreise und die Organisation der Kapitel (RB 187.151) | 2 | as enacted, then each consolidated version: 1 January 2004 to 1 April 2018 |
| `1/187-153/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau zum kirchlichen Stimm- und Wahlrecht (RB 187.153) | 4 | as enacted, then each consolidated version: 20 August 2003 to 15 September 2025 |
| `1/187-171-finanzausgleichsverordnung/` | Verordnung der Evangelischen Synode des Kantons Thurgau über Leistungen der Landeskirche zu Gunsten von finanzschwachen Kirchgemeinden (RB 187.171) | 4 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2024 |
| `1/187-172/` | Verordnung des Kirchenrates zur Verordnung der Evangelischen Synode des Kantons Thurgau über Leistungen der Landeskirche zu Gunsten von finanzschwachen Kirchgemeinden (RB 187.172) | 3 | as enacted, then each consolidated version: 1 January 2011 to 1 January 2022 |
| `1/187-181/` | Reglement der Evangelischen Synode des Kantons Thurgau über den Fonds zur Mitfinanzierung von Aufgaben der Diakonie, der kirchlichen Jugendarbeit und des Gemeindebaus (RB 187.181) | 2 | as enacted, then each consolidated version: 1 January 2013 to 1 January 2023 |
| `1/187-182/` | Reglement des Evangelischen Kirchenrates über den Fonds für Mütter in Not (RB 187.182) | 1 | as enacted, 1 July 2005 |
| `1/187-183/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Unterstützung von Institutionen (RB 187.183) | 1 | as enacted, 1 January 2006 |
| `1/187-191/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau über die Verwaltung und das Rechnungswesen (RB 187.191) | 3 | as enacted, then each consolidated version: 1 January 2018 to 1 January 2025; current textual annex included |
| `1/187-222/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau betreffend die Weiterbildung und Studienurlaube (RB 187.222) | 1 | as enacted, 1 January 2011 |
| `1/187-225/` | Verordnung der Evangelischen Synode des Kantons Thurgau über die Pfarramtsstellvertretung (RB 187.225) | 1 | as enacted, 1 July 2003 |
| `1/187-231/` | Verordnung der Evangelischen Synode des Kantons Thurgau über Ökumene, Mission, Diakonie und Entwicklungszusammenarbeit (RB 187.231) | 1 | as enacted, 1 August 2009 |
| `1/187-261/` | Verordnung des Evangelischen Kirchenrates des Kantons Thurgau über die Aktenführung und Archivierung (RB 187.261) | 1 | as enacted, 1 January 2019 |
| `1/188-26/` | Verordnung der Katholischen Synode des Kantons Thurgau über die Pensionskasse der Katholischen Landeskirche (PKL) (RB 188.26) | 1 | as enacted, 1 July 2013 |
| `1/188-27/` | Stipendienreglement der Katholischen Landeskirche (RB 188.27) | 1 | as enacted, 1 January 2010 |
| `1/188-28/` | Verordnung der Katholischen Synode über den Religionsunterricht an der Volksschule (RB 188.28) | 2 | as enacted, then each consolidated version: 1 August 2001 to 1 August 2016 |
| `1/188-211-besoldungsverordnung/` | Verordnung der Katholischen Synode betreffend die Besoldungen, Taggelder und Entschädigungen (RB 188.211) | 5 | oldest version available, then each consolidated version: 1 January 2009 to 1 January 2026; current textual annex included |
| `1/188-212/` | Verordnung der Katholischen Synode betreffend Kloster Fischingen (RB 188.212) | 1 | as enacted, 1 January 2011 |
| `1/188-215/` | Verordnung der Katholischen Synode über die Gemeindeseelsorge und die caritative Diakonie (RB 188.215) | 1 | as enacted, 17 August 1996 |
| `1/188-216/` | Verordnung der Katholischen Synode des Kantons Thurgau über die Anderssprachigenseelsorge (RB 188.216) | 1 | as enacted, 1 January 2013 |
| `1/188-217/` | Reglement des Katholischen Kirchenrates betreffend Bau- und Strukturhilfefonds (RB 188.217) | 1 | as enacted, 27 April 1991 |
| `1/188-241-grkk/` | Geschäftsreglement des Katholischen Kirchenrats des Kantons Thurgau (RB 188.241) | 1 | as enacted, 1 July 2026 |
| `1/188-251-rwv/` | Verordnung des Katholischen Kirchenrats über das Rechnungswesen (RB 188.251) | 2 | as enacted, then each consolidated version: 1 January 2005 to 1 January 2026; current textual annex included |
| `1/188-252-avfa/` | Ausführungsverordnung des Katholischen Kirchenrats zum Finanzausgleichsgesetz der Katholischen Landeskirche Thurgau (RB 188.252) | 2 | as enacted, then each consolidated version: 1 January 2013 to 1 July 2024 |
| `1/188-272/` | Verordnung des Katholischen Kirchenrates des Kantons Thurgau betreffend die Stiftungsaufsicht (RB 188.272) | 1 | as enacted, 29 January 1983 |
| `1/188-291-av/` | Archivverordnung des Katholischen Kirchenrats (RB 188.291) | 2 | as enacted, then each consolidated version: 2 March 1996 to 1 January 2024 |
| `2/211-34-inventarverordnung/` | Verordnung des Obergerichts über die Errichtung des öffentlichen Inventars (RB 211.34) | 1 | as enacted, 1 January 2011 |
| `2/211-111/` | Verordnung des Regierungsrates über das Zivilstandswesen (RB 211.111) | 3 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2020 |
| `2/211-412/` | Verordnung des Regierungsrates zum Bundesgesetz über das bäuerliche Bodenrecht (RB 211.412) | 1 | as enacted, 1 January 1994 |
| `2/211-423/` | Verordnung des Regierungsrates betreffend die Organisation der Verschreibungsämter und Aufsichtsbehörden über die Viehverpfändung (RB 211.423) | 1 | one version (the oldest available), 1 January 2011 |
| `2/211-431-gnv/` | Verordnung über das Grundbuch- und Notariatswesen (RB 211.431) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2026 |
| `2/211-439-vgnp/` | Verordnung über die Grundbuch- und Notariatsprüfung (RB 211.439) | 3 | oldest version available, then each consolidated version: 6 November 2004 to 1 January 2025 |
| `2/211-442-tg-geoiv/` | Geoinformationsverordnung (RB 211.442) | 6 | as enacted, then each consolidated version: 1 January 2012 to 1 January 2026; current textual annex included |
| `2/211-443-vv/` | Vermessungsverordnung (RB 211.443) | 3 | as enacted, then each consolidated version: 1 January 2012 to 1 January 2026 |
| `2/221-42/` | Verordnung des Regierungsrates über das Handelsregister (RB 221.42) | 1 | as enacted, 1 June 1992 |
| `2/221-214/` | Verordnung des Regierungsrates zur Bundesgesetzgebung über den Konsumkredit (RB 221.214) | 1 | as enacted, 1 March 2006 |
| `2/221-226/` | Verordnung des Regierungsrates zum Bundesgesetz über die landwirtschaftliche Pacht (LPG) vom 4. Oktober 1985 (RB 221.226) | 1 | one version (the oldest available), 1 January 2011 |
| `2/221-251/` | Verordnung des Regierungsrates zum Bundesgesetz vom 28. September 1956 über die Allgemeinverbindlich-erklärung von Gesamtarbeitsverträgen (RB 221.251) | 1 | as enacted, 23 December 1978 |
| `2/221-252/` | Verordnung des Regierungsrates über den Normalarbeitsvertrag für hauswirtschaftliche Arbeitsverhältnisse im Kanton Thurgau (RB 221.252) | 1 | one version (the oldest available), 28 August 2010 |
| `2/221-253/` | Verordnung des Regierungsrates über den Normalarbeitsvertrag für landwirtschaftliche Arbeitsverhältnisse im Kanton Thurgau (RB 221.253) | 1 | as enacted, 1 April 2006 |
| `2/221-254-nav-24h/` | Verordnung des Regierungsrates über den Normalarbeitsvertrag für Angestellte im Haushaltsdienst mit 24-Stunden-Betreuung (RB 221.254) | 1 | as enacted, 28 November 2020 |
| `2/271-31-informationsverordnung/` | Verordnung des Obergerichts über die Information in Zivil- und Strafgerichtsverfahren und die Akteneinsicht durch Dritte (RB 271.31) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 April 2023 |
| `2/281-12-voabk/` | Verordnung über die Organisation des Amtes für Betreibungs- und Konkurswesen (RB 281.12) | 2 | as enacted, then each consolidated version: 1 June 2016 to 1 January 2022 |
| `3/311-41/` | Verordnung des Regierungsrates betreffend den Vollzug der Interkantonalen Vereinbarung über die computergestützte Zusammenarbeit der Kantone bei der Aufklärung von Gewaltdelikten vom 2. April 2009 (ViCLAS-Konkordat) (RB 311.41) | 1 | as enacted, 1 January 2011 |
| `3/311-61-ovsta/` | Verordnung des Regierungsrates über die Organisation der Staatsanwaltschaft (RB 311.61) | 2 | as enacted, then each consolidated version: 1 January 2011 to 1 January 2021; current textual annex included |
| `3/313-11/` | Verordnung betreffend die Zuständigkeiten der kantonalen Behörden gemäss Bundesgesetz über das Verwaltungsstrafrecht (VStrR) (RB 313.11) | 1 | as enacted, 1 January 2011 |
| `3/331-11/` | Verordnung des Regierungsrates über das Strafregister (RB 331.11) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2016 |
| `3/340-31-jvv/` | Justizvollzugsverordnung (RB 340.31) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 December 2021 |
| `4/410-31/` | Verordnung des Regierungsrates über die Vereinigung von Schulgemeinden und Politischen Gemeinden (RB 410.31) | 1 | one version (the oldest available), 1 January 2013 |
| `4/411-111-vsv/` | Volksschulverordnung (RB 411.111) | 9 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2024 |
| `4/411-114-rsv-vs/` | Verordnung über die Rechtsstellung der Lehrpersonen an den Volksschulen (RB 411.114) | 13 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2025; current textual annex included |
| `4/411-115-beurteilungsreglement/` | Reglement über die Beurteilung in der Volksschule (RB 411.115) | 3 | as enacted, then each consolidated version: 1 August 2008 to 1 August 2021 |
| `4/411-116/` | Verordnung des Regierungsrates über die Rechtsstellung der sonderpädagogischen Fachpersonen an der Volksschule (RB 411.116) | 2 | as enacted, then each consolidated version: 1 January 2010 to 1 January 2015 |
| `4/411-411-sonderschulv/` | Verordnung des Regierungsrates über die Sonderschulung, Heilpädagogische Früherziehung, Spitalschulung und spezielle Unterstützungsangebote (RB 411.411) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2021 |
| `4/411-611-beitragsverordnung/` | Verordnung zum Gesetz über Beitragsleistungen an die Schulgemeinden (RB 411.611) | 13 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2026 |
| `4/411-661-msv/` | Musikschulverordnung (RB 411.661) | 6 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2024 |
| `4/412-211-bbo/` | Verordnung über die Organisation des Berufsbildungswesens (RB 412.211) | 7 | oldest version available, then each consolidated version: 11 September 2010 to 1 January 2025 |
| `4/412-212-bbg/` | Verordnung über die berufliche Grundbildung (RB 412.212) | 8 | as enacted, then each consolidated version: 1 January 2015 to 1 January 2026 |
| `4/412-213-bbw/` | Verordnung des Regierungsrates über die höhere Berufsbildung und die berufsorientierte Weiterbildung (RB 412.213) | 2 | as enacted, then each consolidated version: 1 January 2015 to 1 August 2016 |
| `4/412-214-bbb/` | Verordnung über die Brückenangebote, die niederschwelligen Ausbildungsangebote und die kantonalen Integrationskurse (RB 412.214) | 5 | as enacted, then each consolidated version: 1 January 2015 to 1 January 2026 |
| `4/412-215-bbm/` | Verordnung über die Berufsmaturität an den Berufsfachschulen (RB 412.215) | 4 | as enacted, then each consolidated version: 1 August 2015 to 1 August 2026 |
| `4/412-225-reglement-hf-betriebswirtschaft/` | Reglement des Departements für Erziehung und Kultur über die Ausbildung zur diplomierten Betriebswirtschafterin HF oder zum diplomierten Betriebswirtschafter HF (RB 412.225) | 3 | as enacted, then each consolidated version: 29 January 2011 to 1 October 2022 |
| `4/412-227/` | Reglement des Departements für Erziehung und Kultur über die Ausbildung zur diplomierten Pflegefachperson HF (RB 412.227) | 5 | oldest version available, then each consolidated version: 1 August 2012 to 1 January 2026 |
| `4/412-228-reglement-hf-technik/` | Reglement des Departements für Erziehung und Kultur über die Bildungsgänge der höheren Fachschule am Bildungszentrum für Technik (RB 412.228) | 1 | as enacted, 1 August 2025 |
| `4/413-141-rsv-bm/` | Verordnung über die Rechtsstellung der Lehrpersonen an den Berufsfach- und Mittelschulen (RB 413.141) | 11 | oldest version available, then each consolidated version: 1 August 2011 to 1 January 2024; current textual annex included |
| `4/413-142/` | Verordnung über die Organisation der Mittelschulen (RB 413.142) | 2 | as enacted, then each consolidated version: 1 January 2008 to 1 April 2022 |
| `4/413-223/` | Verordnung über die Aufnahme in die Maturitäts- und Fachmittelschulen (RB 413.223) | 3 | oldest version available, then each consolidated version: 1 August 2005 to 1 February 2023 |
| `4/413-224/` | Verordnung über die Ausbildung an der Pädagogischen Maturitätsschule Kreuzlingen (RB 413.224) | 5 | oldest version available, then each consolidated version: 1 August 2012 to 1 August 2028; separate PDF annex remains outside this text record |
| `4/413-226-mkv/` | Verordnung über die Maturitätsabteilung an den thurgauischen Kantonsschulen (RB 413.226) | 5 | oldest version available, then each consolidated version: 1 August 2008 to 1 August 2028; separate PDF annex remains outside this text record |
| `4/413-228-ims-verordnung/` | Verordnung über die Informatikmittelschule der Kantonsschule Frauenfeld (RB 413.228) | 4 | oldest version available, then each consolidated version: 1 January 2008 to 1 August 2026; current textual annex included |
| `4/413-253-rrv-fms/` | Verordnung über die Ausbildung an den Fachmittelschulen der thurgauischen Kantonsschulen (RB 413.253) | 10 | oldest version available, then each consolidated version: 1 January 2011 to 1 August 2025; current textual annex included |
| `4/413-282/` | Reglement über die Maturitätsprüfungen an der Thurgauisch-Schaffhauserischen Maturitätsschule für Erwachsene (RB 413.282) | 2 | oldest version available, then each consolidated version: 1 February 2008 to 1 February 2024 |
| `4/413-284/` | Personalreglement der Thurgauisch-Schaffhauserischen Maturitätsschule für Erwachsene (RB 413.284) | 4 | as enacted, then each consolidated version: 1 February 2014 to 1 February 2024; current textual annex included |
| `4/414-21/` | Reglement über die Studiengänge Primarstufe Schuljahre 1 bis 5 und Primarstufe Schuljahre 3 bis 8 der Pädagogischen Hochschule Thurgau (RB 414.21) | 5 | as enacted, then each consolidated version: 14 November 2009 to 1 September 2023 |
| `4/414-22/` | Reglement über den Masterstudiengang Frühe Kindheit der Pädagogischen Hochschule Thurgau und der Universität Konstanz (RB 414.22) | 2 | as enacted, then each consolidated version: 8 October 2011 to 29 June 2013 |
| `4/414-24/` | Gebührenreglement der Pädagogischen Hochschule Thurgau (RB 414.24) | 4 | oldest version available, then each consolidated version: 6 October 2012 to 18 September 2023; current textual annex included |
| `4/414-25/` | Reglement über den Studiengang Sekundarstufe II der Pädagogischen Hochschule Thurgau (RB 414.25) | 4 | oldest version available, then each consolidated version: 13 November 2010 to 11 May 2024 |
| `4/414-26/` | Reglement über den Studiengang Sekundarstufe I der Pädagogischen Hochschule Thurgau (RB 414.26) | 4 | as enacted, then each consolidated version: 19 March 2011 to 18 September 2023 |
| `4/414-27/` | Personalreglement der Pädagogischen Hochschule Thurgau (RB 414.27) | 7 | as enacted, then each consolidated version: 8 May 2010 to 14 June 2025; current textual annex included |
| `4/414-28/` | Geschäftsreglement der Pädagogischen Hochschule Thurgau (RB 414.28) | 4 | as enacted, then each consolidated version: 25 September 2004 to 14 June 2025 |
| `4/416-11-stipv/` | Stipendienverordnung (RB 416.11) | 7 | oldest version available, then each consolidated version: 1 August 2010 to 1 August 2025; current textual annex included |
| `4/416-21-schulgeldverordnung/` | Verordnung des Regierungsrates betreffend die Übernahme von Schulgeldern (RB 416.21) | 1 | one version (the oldest available), 1 August 2004 |
| `4/432-101/` | Gebührenreglement Staatsarchiv (RB 432.101) | 1 | as enacted, 1 May 2026 |
| `4/432-211/` | Verordnung des Regierungsrates über die Bibliotheken (RB 432.211) | 1 | one version (the oldest available), 24 September 2005 |
| `4/432-311-museumsverordnung/` | Verordnung über die kantonalen Museen (RB 432.311) | 2 | as enacted, then each consolidated version: 1 January 1999 to 1 January 2015 |
| `4/442-11-kulturv/` | Verordnung des Regierungsrates zum Gesetz über die Kulturförderung und die Kulturpflege (RB 442.11) | 3 | oldest version available, then each consolidated version: 24 December 2005 to 1 May 2018 |
| `4/450-11-tg-nhv/` | Verordnung zum Schutz und zur Pflege der Natur und der Heimat (RB 450.11) | 6 | oldest version available, then each consolidated version: 1 November 2012 to 1 July 2023; current textual annex included |
| `5/511-54/` | Verordnung des Regierungsrates über die Zuständigkeit für Disziplinarstrafen und den Vollzug von Urteilen im Bereich des Militärstrafgesetzes (RB 511.54) | 1 | as enacted, 1 January 2013 |
| `5/514-52/` | Verordnung des Regierungsrates über den Vollzug der eidgenössischen Waffengesetzgebung (RB 514.52) | 1 | one version (the oldest available), 1 July 2012 |
| `5/520-11/` | Verordnung des Regierungsrates zum Einführungsgesetz zur Bundesgesetzgebung über den Zivilschutz (RB 520.11) | 3 | as enacted, then each consolidated version: 1 January 2005 to 1 February 2015 |
| `5/530-11/` | Verordnung des Regierungsrates zum Gesetz über die Bewältigung von ausserordentlichen Lagen (RB 530.11) | 2 | as enacted, then each consolidated version: 1 September 2005 to 1 January 2022 |
| `5/541-11/` | Verordnung des Regierungsrates über den Vollzug des Konkordates über Massnahmen gegen Gewalt anlässlich von Sportveranstaltungen und des Bundesgesetzes über Massnahmen zur Wahrung der inneren Sicherheit (RB 541.11) | 2 | as enacted, then each consolidated version: 1 January 2010 to 1 February 2015 |
| `5/551-6/` | Verordnung des Regierungsrates über die Datenbearbeitung durch die Kantonspolizei (RB 551.6) | 1 | as enacted, 1 July 2012 |
| `5/551-11-polv/` | Polizeiverordnung (RB 551.11) | 4 | as enacted, then each consolidated version: 1 July 2012 to 1 June 2024 |
| `5/551-41-beforderungsverordnung-befv/` | Verordnung über die Beförderungen der Polizistinnen und Polizisten (RB 551.41) | 2 | oldest version available, then each consolidated version: 1 January 2012 to 1 October 2025 |
| `5/552-12/` | Verordnung des Regierungsrates zur Interkantonalen Vereinbarung über die polizeiliche Zusammenarbeit vom 21. Januar 1976 (RB 552.12) | 1 | one version (the oldest available), 1 January 1991 |
| `5/553-1/` | Verordnung des Regierungsrates über die privaten polizeiähnlichen Tätigkeiten (RB 553.1) | 1 | one version (the oldest available), 1 January 1991 |
| `5/554-121/` | Verordnung des Regierungsrates über den Vollzug der eidgenössischen Reisendengewerbegesetzgebung (RB 554.121) | 1 | as enacted, 1 January 2003 |
| `6/611-11-fhv/` | Finanzhaushaltsverordnung (RB 611.11) | 7 | as enacted, then each consolidated version: 1 January 2012 to 1 January 2026 |
| `6/611-14/` | Verordnung des Regierungsrates über den Vollzug des Bundesbeschlusses über die Sperrung und die Freigabe von Krediten im Voranschlag der Schweizerischen Eidgenossenschaft (Kreditsperrungsbeschluss, KSB) (RB 611.14) | 1 | as enacted, 1 January 1997 |
| `6/611-21/` | Verordnung über die Überprüfung der Lohngleichheitsanalyse (RB 611.21) | 1 | as enacted, 1 January 2022 |
| `6/613-11-fav/` | Finanzausgleichsverordnung (RB 613.11) | 5 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2019; current textual annex included |
| `6/631-1-vgv/` | Verordnung des Grossen Rates über die Gebühren der kantonalen Verwaltungsbehörden (RB 631.1) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2016 |
| `6/631-11-rrv-vgv/` | Verordnung des Regierungsrates über die Gebühren der kantonalen Verwaltungsbehörden (RB 631.11) | 2 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2016 |
| `6/638-1-vgg/` | Verordnung des Grossen Rates über die Gebühren der Strafverfolgungs- und Gerichtsbehörden (RB 638.1) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2022 |
| `6/640-11-stv/` | Steuerverordnung (RB 640.11) | 12 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2025 |
| `6/640-12-schav/` | Grundstückschätzungsverordnung (RB 640.12) | 4 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2024 |
| `6/640-13-vakp/` | Verordnung über den Ausgleich der kalten Progression (RB 640.13) | 3 | as enacted, then each consolidated version: 1 January 2023 to 1 January 2025 |
| `6/640-14-ev/` | Verordnung über die Entschädigung der Gemeindesteuerämter (RB 640.14) | 1 | as enacted, 1 January 2025 |
| `6/640-21/` | Berufskostenverordnung (RB 640.21) | 4 | oldest version available, then each consolidated version: 1 January 2009 to 1 January 2022 |
| `6/640-22/` | Verordnung über die Anrechnung ausländischer Quellensteuern (RB 640.22) | 2 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2020 |
| `6/641-21-hundev/` | Hundeverordnung (RB 641.21) | 4 | oldest version available, then each consolidated version: 1 January 2008 to 1 May 2025 |
| `6/642-2/` | Verordnung des Regierungsrates zum Bundesgesetz über die Verrechnungssteuer (VStG) (RB 642.2) | 1 | one version (the oldest available), 1 January 2001 |
| `6/642-11/` | Verordnung des Regierungsrates zum Bundesgesetz über die direkte Bundessteuer (DBG) (RB 642.11) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2016 |
| `6/661-11/` | Verordnung des Regierungsrates zum Bundesgesetz über die Wehrpflichtersatzabgabe (RB 661.11) | 2 | oldest version available, then each consolidated version: 12 January 2008 to 8 February 2014 |
| `7/700-1-pbv/` | Verordnung zum Planungs- und Baugesetz und zur Interkantonalen Vereinbarung über die Harmonisierung der Baubegriffe (RB 700.1) | 12 | as enacted, then each consolidated version: 1 January 2013 to 1 November 2026; current textual annexes included |
| `7/700-3-ksv/` | Kleinsiedlungsverordnung (RB 700.3) | 2 | as enacted, then each consolidated version: 16 May 2020 to 8 October 2022; current textual annex included |
| `7/700-41-gvksv/` | Verordnung zum Gesetz über Vereinbarungen zur Milderung finanzieller Härtefälle von raumplanerischen Massnahmen in Kleinsiedlungen (RB 700.41) | 1 | as enacted, 1 April 2023 |
| `7/708-11-feuerschutzverordnung-fsv/` | Verordnung des Regierungsrates zum Gesetz über den Feuerschutz (RB 708.11) | 4 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2021; current textual annex included |
| `7/720-11-vob/` | Verordnung über das öffentliche Beschaffungswesen (RB 720.11) | 1 | as enacted, 1 April 2022; current textual annex included |
| `7/721-11-wbsnv/` | Verordnung des Regierungsrates zum Gesetz über den Wasserbau und den Schutz vor gravitativen Naturgefahren (RB 721.11) | 5 | oldest version available, then each consolidated version: 1 January 2008 to 30 May 2020 |
| `7/721-81-wnv/` | Verordnung des Regierungsrates zum Wassernutzungsgesetz (RB 721.81) | 2 | oldest version available, then each consolidated version: 14 April 2012 to 1 January 2016 |
| `7/723-11-unv/` | Verordnung des Regierungsrates zum Gesetz über die Nutzung des Untergrundes (RB 723.11) | 1 | as enacted, 1 April 2016 |
| `7/725-10-strwv/` | Verordnung zum Gesetz über Strassen und Wege (RB 725.10) | 3 | oldest version available, then each consolidated version: 1 January 2008 to 1 July 2023 |
| `7/725-11/` | Verordnung des Regierungsrates zur Einführung des Bundesgesetzes über die Nationalstrassen (RB 725.11) | 2 | as enacted, then each consolidated version: 18 November 1997 to 1 June 2015 |
| `7/725-12-ggv/` | Verordnung des Regierungsrates über die Gebühren für den gesteigerten Gemeingebrauch von Kantonsstrassen und -wegen (RB 725.12) | 1 | as enacted, 1 January 2018 |
| `7/725-16/` | Verordnung des Regierungsrates über die Offenhaltung der Versorgungsrouten für Ausnahmetransporte (RB 725.16) | 3 | as enacted, then each consolidated version: 18 November 1997 to 1 March 2019 |
| `7/731-11-env/` | Energienutzungsverordnung (RB 731.11) | 4 | oldest version available, then each consolidated version: 29 October 2011 to 1 January 2025; textual annex pages included; figure pages deferred |
| `7/741-2/` | Verordnung des Regierungsrates zum Strassenverkehrsgesetz und den Nebenerlassen (RB 741.2) | 3 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2018 |
| `7/741-11-svav/` | Strassenverkehrsabgabenverordnung (RB 741.11) | 3 | as enacted, then each consolidated version: 1 January 2011 to 1 January 2023 |
| `7/742-11-fovv/` | Verordnung des Regierungsrates zum Gesetz über die Förderung des öffentlichen Verkehrs (RB 742.11) | 2 | oldest version available, then each consolidated version: 29 October 2011 to 1 January 2016 |
| `7/746-1-rlv/` | Verordnung zur eidgenössischen Rohrleitungsgesetzgebung (RB 746.1) | 2 | as enacted, then each consolidated version: 1 April 2011 to 2 April 2022 |
| `7/747-11/` | Verordnung des Regierungsrates über die Gebühren der Schiffahrtskontrolle (RB 747.11) | 1 | as enacted, 1 January 1998 |
| `7/747-21/` | Verordnung des Regierungsrates zum Gesetz über die Wasserfahrzeugsteuer (RB 747.21) | 1 | as enacted, 1 January 2000 |
| `7/748-11/` | Verordnung des Regierungsrates zur Luftfahrtgesetzgebung des Bundes (RB 748.11) | 1 | one version (the oldest available), 1 January 2011 |
| `8/811-121-gesbv/` | Gesundheitsberufeverordnung (RB 811.121) | 7 | oldest version available, then each consolidated version: 1 October 2009 to 1 July 2024 |
| `8/811-314/` | Verordnung des Regierungsrates über die Rechtsstellung der Patienten und Patientinnen (RB 811.314) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 September 2015 |
| `8/812-2-hmv/` | Heilmittelverordnung (RB 812.2) | 5 | as enacted, then each consolidated version: 1 January 2002 to 1 July 2024 |
| `8/812-41-vta/` | Verordnung über Plakatwerbung und Jugendschutz für Tabak und Alkohol (RB 812.41) | 1 | as enacted, 1 January 2023 |
| `8/812-51/` | Verordnung des Regierungsrates zum Vollzug der eidgenössischen Gesetzgebung zum Schutz vor Passivrauchen (RB 812.51) | 1 | as enacted, 1 May 2010 |
| `8/814-03-usgv/` | Verordnung zur Umweltschutzgesetzgebung (RB 814.03) | 3 | as enacted, then each consolidated version: 31 December 2011 to 1 July 2023 |
| `8/814-011/` | Verordnung zur Umweltverträglichkeitsprüfung (RB 814.011) | 5 | oldest version available, then each consolidated version: 19 September 2009 to 23 December 2023; current textual annex included |
| `8/814-041-abfallverordnung/` | Verordnung zum Gesetz über die Abfallbewirtschaftung (RB 814.041) | 2 | oldest version available, then each consolidated version: 31 December 2011 to 1 January 2025 |
| `8/814-211-rrv-eg-gschg/` | Verordnung zum Bundesgesetz und zum Einführungsgesetz zum Bundesgesetz über den Schutz der Gewässer (RB 814.211) | 3 | oldest version available, then each consolidated version: 1 April 1999 to 29 March 2025 |
| `8/814-811-rrv-chemg/` | Verordnung des Regierungsrates zur Chemikaliengesetzgebung des Bundes (RB 814.811) | 1 | one version (the oldest available), 31 December 2011 |
| `8/817-21/` | Verordnung des Regierungsrates über den Vollzug der Bundesgesetzgebung über Lebensmittel und Gebrauchsgegenstände (RB 817.21) | 2 | oldest version available, then each consolidated version: 1 June 2004 to 1 April 2018; current textual annex included |
| `8/818-12/` | Verordnung des Regierungsrates über den Vollzug des Bundesgesetzes über die Bekämpfung übertragbarer Krankheiten des Menschen (RB 818.12) | 2 | oldest version available, then each consolidated version: 1 January 2000 to 1 May 2016 |
| `8/819-11-vetv/` | Verordnung über das Veterinärwesen (RB 819.11) | 3 | as enacted, then each consolidated version: 1 April 2022 to 1 May 2025 |
| `8/821-421/` | Verordnung des Regierungsrates betreffend Bestellung einer kantonalen Einigungsstelle (RB 821.421) | 1 | one version (the oldest available), 18 November 1997 |
| `8/822-11/` | Verordnung des Regierungsrates zur Bundesgesetzgebung über die Arbeit in Industrie, Gewerbe und Handel (RB 822.11) | 1 | one version (the oldest available), 26 February 1991 |
| `8/822-31/` | Verordnung des Regierungsrates zum Bundesgesetz über die Heimarbeit (Heimarbeitsgesetz) (RB 822.31) | 1 | as enacted, 1 January 1984 |
| `8/823-20/` | Verordnung des Regierungsrates zur Bundesgesetzgebung über die in die Schweiz entsandten Arbeitnehmerinnen und Arbeitnehmer sowie zur Bundesgesetzgebung gegen die Schwarzarbeit (RB 823.20) | 1 | as enacted, 1 January 2008 |
| `8/831-10/` | Verordnung des Regierungsrates zum Einführungsgesetz über die Alters- und Hinterlassenenversicherung und über die Invalidenversicherung (RB 831.10) | 3 | oldest version available, then each consolidated version: 1 June 2004 to 1 June 2014 |
| `8/831-14-vkbv/` | Verordnung des Regierungsrates über die Verwaltungskostenbeiträge an die AHV/IV/EO/FL (RB 831.14) | 2 | oldest version available, then each consolidated version: 1 January 1993 to 1 January 2019 |
| `8/831-31-tg-elv/` | Verordnung zum Gesetz über Ergänzungsleistungen zur Alters-, Hinterlassenen- und Invalidenversicherung (RB 831.31) | 11 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2026 |
| `8/831-411-gebr/` | Gebührenreglement (RB 831.411) | 4 | as enacted, then each consolidated version: 1 January 2011 to 1 January 2026; current textual annex included |
| `8/832-10-tg-kvv/` | Krankenversicherungsverordnung (RB 832.10) | 20 | as enacted, then each consolidated version: 1 January 2012 to 1 January 2026; current textual annex included |
| `8/832-12-vezl/` | Verordnung über die Einschränkung der Zulassung von Leistungserbringern und Leistungserbringerinnen zur Tätigkeit zulasten der obligatorischen Krankenpflegeversicherung (RB 832.12) | 4 | as enacted, then each consolidated version: 1 September 2013 to 1 February 2026 |
| `8/832-20/` | Verordnung des Regierungsrates zum Bundesgesetz vom 20. März 1981 über die Unfallversicherung (RB 832.20) | 1 | one version (the oldest available), 18 November 1997 |
| `8/836-11-tg-famzv/` | Familienzulagenverordnung (RB 836.11) | 7 | oldest version available, then each consolidated version: 1 January 2012 to 1 January 2026 |
| `8/836-21/` | Reglement der Familienausgleichskasse des Kantons Thurgau (RB 836.21) | 2 | oldest version available, then each consolidated version: 1 June 2004 to 1 June 2014 |
| `8/836-41-aliv/` | Alimentenhilfeverordnung (RB 836.41) | 2 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2022 |
| `8/837-11-masv/` | Verordnung über Massnahmen gegen die Arbeitslosigkeit und zur Standortförderung (RB 837.11) | 4 | oldest version available, then each consolidated version: 1 January 2006 to 1 April 2026 |
| `8/837-31-kassenreglement/` | Reglement des Regierungsrates über die Arbeitslosenkasse des Kantons Thurgau (RB 837.31) | 1 | one version (the oldest available), 18 November 1997 |
| `8/842-11/` | Verordnung des Regierungsrates zur Gesetzgebung über Massnahmen zur Förderung des Wohnungsbaues (RB 842.11) | 1 | as enacted, 15 May 1980 |
| `8/842-15/` | Verordnung des Regierungsrates zum Bundesgesetz über die Verbesserung der Wohnverhältnisse in Berggebieten (RB 842.15) | 1 | one version (the oldest available), 1 January 1998 |
| `8/850-11-shv/` | Sozialhilfeverordnung (RB 850.11) | 8 | oldest version available, then each consolidated version: 1 January 2013 to 1 January 2026 |
| `8/850-61-ivse-verordnung/` | Verordnung des Regierungsrates zur Interkantonalen Vereinbarung für soziale Einrichtungen (RB 850.61) | 1 | one version (the oldest available), 1 January 2013 |
| `8/850-71-hav/` | Heimaufsichtsverordnung (RB 850.71) | 3 | oldest version available, then each consolidated version: 1 January 2013 to 1 June 2023 |
| `9/910-11-lwv/` | Landwirtschaftsverordnung (RB 910.11) | 8 | oldest version available, then each consolidated version: 1 July 2010 to 1 August 2024; current textual annex included |
| `9/913-21-meliorationsverordnung-melv/` | Verordnung des Regierungsrates zum Gesetz über Bodenverbesserungen und landwirtschaftliche Hochbauten (RB 913.21) | 1 | one version (the oldest available), 6 May 2006 |
| `9/921-11-waldv/` | Waldverordnung (RB 921.11) | 3 | oldest version available, then each consolidated version: 1 January 2008 to 1 January 2026 |
| `9/921-13/` | Revierförsterverordnung (RB 921.13) | 3 | as enacted, then each consolidated version: 2 November 2013 to 1 January 2026 |
| `9/922-11-jgrv/` | Verordnung des Regierungsrates zum Gesetz über die Jagd und den Schutz wildlebender Säugetiere und Vögel (RB 922.11) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 April 2018 |
| `9/923-11-fiv/` | Fischereiverordnung (RB 923.11) | 2 | oldest version available, then each consolidated version: 1 January 2011 to 1 January 2023; current textual annex included |
| `9/923-421/` | Reglement des Departementes für Justiz und Sicherheit über die Verpachtung der Gemeindefischereirechte (RB 923.421) | 2 | oldest version available, then each consolidated version: 29 September 2001 to 1 January 2023 |
| `9/935-21-kspv/` | Kleinspielverordnung (RB 935.21) | 1 | as enacted, 1 January 2021 |
| `9/935-523-lfv/` | Lotteriefondsverordnung (RB 935.523) | 4 | oldest version available, then each consolidated version: 1 January 2006 to 1 June 2025 |
| `9/941-21/` | Verordnung des Regierungsrates über den Vollzug der Bundesgesetzgebung über das Messwesen (RB 941.21) | 2 | as enacted, then each consolidated version: 30 June 2007 to 1 December 2014 |
| `9/941-41/` | Verordnung des Regierungsrates zur eidgenössischen Sprengstoffgesetzgebung (RB 941.41) | 1 | one version (the oldest available), 1 January 2011 |
| `9/942-21/` | Verordnung des Regierungsrates betreffend die Anschrift der Detailpreise (RB 942.21) | 1 | one version (the oldest available), 1 January 2011 |
| `9/956-11/` | Reglement des Grossen Rates über die Organisation der Gebäudeversicherung des Kantons Thurgau (RB 956.11) | 1 | one version (the oldest available), 9 May 1983 |
| `9/956-12/` | Reglement des Verwaltungsrates über die Versicherungsbedingungen der Gebäudeversicherung (RB 956.12) | 1 | one version (the oldest available), 1 January 1989 |
| `9/956-13/` | Schätzungsverordnung des Verwaltungsrates der Gebäudeversicherung (RB 956.13) | 1 | one version (the oldest available), 1 January 2012 |
| `9/956-21/` | Reglement des Verwaltungsrates der Gebäudeversicherung über die Abgrenzung von Gebäude und Fahrhabe (RB 956.21) | 1 | as enacted, 1 January 2012; current textual annex included |
| `9/956-121/` | Geschäftsreglement der Gebäudeversicherung des Kantons Thurgau (RB 956.121) | 1 | one version (the oldest available), 1 January 2012 |
| `1/110/` | Übereinkunft zwischen dem Grossherzogtum Baden und dem Kanton Thurgau betreffend die Grenzberichtigung bei Konstanz (RB 110) | 1 | oldest version available; current text in force 1831-03-28 |
| `1/111/` | Beschluss der Regierungs-Kommission betreffend die Bestimmung von Farbe, Wappen und Siegel des Kantons (RB 111) | 1 | oldest version available; current text in force 1979-01-01 |
| `1/132/` | Übereinkunft zwischen den Kantonen Zürich und Thurgau betreffend die Grenzgemeinde zürcherisch und thurgauisch Wilen (RB 132) | 1 | oldest version available; current text in force 1886-11-22 |
| `1/142-611/` | Weisung des Departementes für Justiz und Sicherheit betreffend Kleiner Grenzverkehr mit Deutschland (RB 142.611) | 1 | oldest version available; current text in force 2011-01-01 |
| `1/142-621/` | Weisung des Departementes für Justiz und Sicherheit betreffend Kleiner Grenzverkehr mit Österreich (RB 142.621) | 1 | oldest version available; current text in force 2011-01-01 |
| `1/170-72/` | Open Government Data Verordnung (RB 170.72) | 1 | oldest version available; current text in force 2025-06-01 |
| `1/171-1/` | Geschäftsordnung des Grossen Rats des Kantons Thurgau (RB 171.1) | 1 | oldest version available; current text in force 2024-05-22 |
| `1/171-11/` | Beschluss des Grossen Rats über die Entschädigung seiner Mitglieder und der Fraktionen (RB 171.11) | 1 | oldest version available; current text in force 2024-05-22 |
| `1/171-111/` | Richtlinien zur Umsetzung von § 29 Abs. 2 der Kantonsverfassung über die Unvereinbarkeit (RB 171.111) | 1 | oldest version available; current text in force 2022-03-19 |
| `1/172-2/` | Vereinbarung über die Konferenz der Kantonsregierungen (RB 172.2) | 1 | oldest version available; current text in force 1993-11-08 |
| `1/172-41/` | Richtlinien für die Kommunikation der Kantonalen Verwaltung Thurgau (RB 172.41) | 1 | oldest version available; current text in force 2023-09-01 |
| `1/176-31/` | Anwaltstarif in Zivil- und Strafsachen (RB 176.31) | 1 | oldest version available; current text in force 2025-01-01 |
| `1/187-11/` | Verfassung der Evangelischen Landeskirche des Kantons Thurgau (RB 187.11) | 1 | oldest version available; current text in force 2004-06-01 |
| `1/187-12/` | Kirchenordnung der Evangelischen Landeskirche des Kantons Thurgau (RB 187.12) | 1 | oldest version available; current text in force 2025-01-01 |
| `1/187-21/` | Konkordat betreffend die gemeinsame Ausbildung der evangelisch-reformierten Pfarrerinnen und Pfarrer und ihre Zulassung zum Kirchendienst (RB 187.21) | 1 | oldest version available; current text in force 2019-01-01 |
| `1/187-51/` | Übereinkunft betreffend die kirchliche Besorgung der in Grenzgebieten des Kantons St. Gallen wohnenden Evangelischen, welche für ihre kirchlichen Angelegenheiten einer benachbarten Pfarrgemeinde des Kantons Thurgau zugeteilt werden (RB 187.51) | 1 | oldest version available; current text in force 2008-01-01 |
| `1/187-53/` | Vertrag zwischen den Kantonen Schaffhausen und Thurgau betreffend die evangelisch-reformierte Kirchgemeinde Burg bei Stein am Rhein (RB 187.53) | 1 | oldest version available; current text in force 1918-07-03 |
| `1/187-221/` | Anstellungsrichtlinien der Evangelischen Synode des Kantons Thurgau für katechetisch und sozial-diakonisch Tätige der Kirchgemeinden (RB 187.221) | 1 | oldest version available; current text in force 2022-01-01 |
| `1/187-511/` | Übereinkunft zwischen dem evangelischen Kirchenrat des Kantons St. Gallen und dem evangelischen Kirchenrat des Kantons Thurgau betreffend Aufhebung der bisherigen kirchlichen Zuteilung der Evangelischen in den politischen Gemeinden Wil und Bronschhofen zu der Gemeinde Sirnach und Einverleibung der evangelischen Einwohner der thurgauischen Ortschaft Rickenbach in die neu zu gründende Kirchgemeinde Wil (RB 187.511) | 1 | oldest version available; current text in force 1889-07-03 |
| `1/187-512/` | Nachtrag zur Übereinkunft vom 11./14. Juni 1889 betreffend Zuteilung der evangelischen Einwohner zu Rickenbach und Wilen an die evangelische Kirchgemeinde Wil (RB 187.512) | 1 | oldest version available; current text in force 1890-06-13 |
| `1/187-520/` | Übereinkunft zwischen den Ständen Zürich und Thurgau betreffend definitive Regulierung der kirchlichen Verhältnisse der Höfe Renggerschwil, Scheurli und Emmerwies (RB 187.520) | 1 | oldest version available; current text in force 1846-04-18 |
| `1/187-521/` | Übereinkunft zwischen den Kantonen Zürich und Thurgau betreffend die Grenzortschaften zürcherisch und thurgauisch Wilen (RB 187.521) | 1 | oldest version available; current text in force 1972-09-13 |
| `1/187-522/` | Vertrag zwischen dem Evangelischen Kirchenrat des Kantons Thurgau und dem Regierungsrat des Kantons Zürich über die Bereinigung der Grenzen zwischen der Evangelischen Kirchgemeinde Aadorf-Aawangen und der Evangelisch-reformierten Kirchgemeinde Elgg (RB 187.522) | 1 | oldest version available; current text in force 1974-04-01 |
| `1/187-523/` | Vertrag zwischen dem Regierungsrat des Kantons Zürich und dem evangelischen Kirchenrat des Kantons Thurgau über die Kirchenverhältnisse der Höfe Reggtal, Meiersboden und Horn (RB 187.523) | 1 | oldest version available; current text in force 1926-05-10 |
| `1/187-524/` | Vertrag zwischen dem Evangelischen Kirchenrat des Kantons Thurgau und dem Regierungsrat des Kantons Zürich über die Änderung der Grenzverhältnisse zwischen der Evangelischen Kirchgemeinde Dussnang und der Evangelisch-reformierten Kirchgemeinde Sitzberg (RB 187.524) | 1 | oldest version available; current text in force 1998-01-01 |
| `1/187-525/` | Übereinkunft «Diakonie Schweiz» (RB 187.525) | 1 | oldest version available; current text in force 2017-07-01 |
| `1/187-531/` | Ausführungsvertrag zwischen den evangelischen Kirchenräten von Schaffhausen und Thurgau betreffend die evangelische Kirchgemeinde Burg bei Stein am Rhein (RB 187.531) | 1 | oldest version available; current text in force 1918-07-03 |
| `1/188-11/` | Übereinkunft zwischen dem Heiligen Stuhl und den Regierungen der Kantone Luzern, Bern, Solothurn und Zug betreffend die Wiederherstellung und neue Umschreibung des Bistums Basel (RB 188.11) | 1 | oldest version available; current text in force 1978-07-19 |
| `1/188-12/` | Übereinkunft zwischen dem Heiligen Stuhl und der Regierung des Kantons Thurgau betreffend den Beitritt des hohen Standes Thurgau zum Bistum Basel (RB 188.12) | 1 | oldest version available; current text in force 1829-06-03 |
| `1/188-13/` | Übereinkunft zwischen den Ständen Luzern, Bern, Solothurn und Zug betreffend die Organisation des Bistums Basel (RB 188.13) | 1 | oldest version available; current text in force 1828-03-29 |
| `1/188-21/` | Verfassung der Katholischen Landeskirche des Kantons Thurgau (RB 188.21) | 1 | oldest version available; current text in force 2022-01-01 |
| `1/188-24/` | Geschäftsordnung der Katholischen Synode des Kantons Thurgau (RB 188.24) | 1 | oldest version available; current text in force 2024-01-01 |
| `1/188-31/` | Übereinkunft zwischen dem katholischen Administrationsrat des Kantons St. Gallen und dem katholischen Kirchenrat des Kantons Thurgau betreffend die Kollaturverhältnisse in Hagenwil, Sitterdorf und Rickenbach (RB 188.31) | 1 | oldest version available; current text in force 1869-08-06 |
| `1/188-33/` | Vereinbarung über die Pastoration und die Steuerpflicht der auf dem Gebiet des Hofes Raach wohnhaften Katholiken (RB 188.33) | 1 | oldest version available; current text in force 1984-01-16 |
| `1/188-34/` | Vereinbarung über die Pastoration und die Steuerpflicht der auf dem Gebiet des Hofes Ruggisberg wohnhaften Katholiken (RB 188.34) | 1 | oldest version available; current text in force 1984-01-16 |
| `1/188-131/` | Zusatzvereinbarung zwischen dem Schweizerischen Bundesrat und dem Heiligen Stuhl über die Organisation des Bistums Basel (RB 188.131) | 1 | oldest version available; current text in force 1978-07-19 |
| `1/188-271/` | Weisung des Katholischen Kirchenrates betreffend Verwendung der katholischen Armenfonds (RB 188.271) | 1 | oldest version available; current text in force 1966-11-26 |
| `2/211-24/` | Kindes- und Erwachsenenschutzverordnung (RB 211.24) | 1 | oldest version available; current text in force 2026-01-01 |
| `2/211-435/` | Übereinkunft zwischen den Kantonen Zürich und Thurgau betreffend die Beurkundung und die grundbuchliche Behandlung von Rechtsgeschäften über Grundstücke, die in den beiden Kantonen liegen (RB 211.435) | 1 | oldest version available; current text in force 1927-02-04 |
| `2/211-436/` | Übereinkommen zwischen den Regierungen der Kantone St. Gallen und Thurgau betreffend die Beurkundung und die grundbuchliche Behandlung von Rechtsgeschäften über dingliche Rechte an Grundstücken, die in beiden Kantonen liegen (RB 211.436) | 1 | oldest version available; current text in force 1938-11-29 |
| `2/211-445/` | Geoinformationsweisung (RB 211.445) | 1 | oldest version available; current text in force 2026-01-01 |
| `2/218-5/` | Übereinkunft zwischen den Kantonen Zürich und Thurgau betreffend die neue Feststellung der notarialischen Fertigungsgrenze für die auf der Kantonsgrenze Zürich-Thurgau liegenden Grundstücke der Gemeinden Ossingen, Waltalingen, zürcherisch Wilen und Oberneunforn (RB 218.5) | 1 | oldest version available; current text in force 1907-11-30 |
| `2/271-11/` | Zivil- und Strafrechtspflegeverordnung (RB 271.11) | 1 | oldest version available; current text in force 2025-10-01 |
| `2/281-31/` | Übereinkunft zwischen der Schweizerischen Eidgenossenschaft und der Krone Württemberg betreffend die Konkursverhältnisse und die gleiche Behandlung der beiderseitigen Staatsangehörigen in Konkursfällen (RB 281.31) | 1 | oldest version available; current text in force 1826-05-13 |
| `2/281-32/` | Übereinkunft zwischen den schweizerischen Kantonen Zürich, Bern, Luzern, Unterwalden (ob und nid dem Wald), Freiburg, Solothurn, Basel (Stadt- und Landteil), Schaffhausen, St. Gallen, Graubünden, Aargau, Thurgau, Tessin, Waadt, Wallis, Neuenburg, Genf sowie Appenzell AR und dem Königreich Bayern über gleichmässige Behandlung der gegenseitigen Staatsangehörigen in Konkursfällen (RB 281.32) | 1 | oldest version available; current text in force 1834-06-27 |
| `3/311-4/` | Interkantonale Vereinbarung (beziehungsweise Konkordat) über die computergestützte Zusammenarbeit der Kantone bei der Aufklärung von Gewaltdelikten (RB 311.4) | 1 | oldest version available; current text in force 2011-01-01 |
| `3/341-1/` | Konkordat der ostschweizerischen Kantone über den Vollzug von Strafen und Massnahmen (RB 341.1) | 1 | oldest version available; current text in force 2007-01-01 |
| `4/411-71/` | Vereinbarung über die Schul- und Steuerverhältnisse in Grenzgebieten des Kantons St. Gallen zum Kanton Thurgau (RB 411.71) | 1 | oldest version available; current text in force 1988-01-01 |
| `4/411-72/` | Vereinbarung über den Schulbesuch der Kinder von Steinach auf der Oberstufe (RB 411.72) | 1 | oldest version available; current text in force 1998-08-01 |
| `4/411-74/` | Rahmenvertrag zwischen dem Kanton Thurgau und dem Kanton Zürich über den kantonsübergreifenden Schulbesuch (RB 411.74) | 1 | oldest version available; current text in force 2000-01-01 |
| `4/411-75/` | Konkordat über die Schulkoordination (RB 411.75) | 1 | oldest version available; current text in force 1970-12-14 |
| `4/412-612/` | Vereinbarung über die Leistung von Schulbeiträgen für Auszubildende an Schulen der Sekundarstufe II (RB 412.612) | 1 | oldest version available; current text in force 2001-08-01 |
| `4/412-613/` | Interkantonale Vereinbarung über die Beiträge an die Ausbildungskosten in der beruflichen Grundbildung (RB 412.613) | 1 | oldest version available; current text in force 2007-08-07 |
| `4/412-615/` | Interkantonale Vereinbarung über die Anerkennung von Ausbildungsabschlüssen (RB 412.615) | 1 | oldest version available; current text in force 2017-01-01 |
| `4/412-618/` | Interkantonale Fachhochschulvereinbarung ab 2005 (RB 412.618) | 1 | oldest version available; current text in force 2005-10-01 |
| `4/412-620/` | Interkantonale Vereinbarung über Beiträge an die Bildungsgänge der höheren Fachschulen (RB 412.620) | 1 | oldest version available; current text in force 2014-01-01 |
| `4/412-633/` | Vereinbarung über die Ost – Ostschweizer Fachhochschule (RB 412.633) | 1 | oldest version available; current text in force 2020-09-01 |
| `4/412-636/` | Interkantonale Vereinbarung über die Hochschule für Heilpädagogik Zürich (RB 412.636) | 1 | oldest version available; current text in force 2001-02-07 |
| `4/412-637/` | Vereinbarung über den Ausbau und Betrieb der Interkantonalen Försterschule Maienfeld (RB 412.637) | 1 | oldest version available; current text in force 1991-10-23 |
| `4/413-12/` | Beschluss des Grossen Rates betreffend Standorte der Berufsfach- und Mittelschulen (RB 413.12) | 1 | oldest version available; current text in force 2008-01-01 |
| `4/413-13/` | Vereinbarung über die Beteiligung des Kantons Thurgau an der Kantonsschule Wil (RB 413.13) | 1 | oldest version available; current text in force 2012-06-01 |
| `4/413-28/` | Vereinbarung über die Thurgauisch-Schaffhauserische Maturitätsschule für Erwachsene (RB 413.28) | 1 | oldest version available; current text in force 2018-01-01 |
| `4/414-1/` | Interkantonale Vereinbarung über die Beiträge an die Ausbildungskosten von universitären Hochschulen (RB 414.1) | 1 | oldest version available; current text in force 2022-01-01 |
| `4/414-3/` | Interkantonale Vereinbarung über den schweizerischen Hochschulbereich (RB 414.3) | 1 | oldest version available; current text in force 2017-01-01 |
| `4/414-243/` | Disziplinarordnung der Pädagogischen Hochschule Thurgau (RB 414.243) | 1 | oldest version available; current text in force 2010-12-11 |
| `4/415-11/` | Sportförderungs- und Sportfondsverordnung (RB 415.11) | 1 | oldest version available; current text in force 2026-08-01 |
| `4/416-12/` | Interkantonale Vereinbarung zur Harmonisierung von Ausbildungsbeiträgen (RB 416.12) | 1 | oldest version available; current text in force 2013-03-01 |
| `4/416-31/` | Interkantonale Vereinbarung für Schulen mit spezifisch-strukturierten Angeboten für Hochbegabte (RB 416.31) | 1 | oldest version available; current text in force 2004-08-01 |
| `4/416-41/` | Interkantonale Vereinbarung für schulische Angebote in Spitälern (RB 416.41) | 1 | oldest version available; current text in force 2026-01-01 |
| `4/442-2/` | Vereinbarung über die interkantonale Zusammenarbeit und den Lastenausgleich im Bereich der Kultureinrichtungen von überregionaler Bedeutung (RB 442.2) | 1 | oldest version available; current text in force 2011-01-01 |
| `4/450-65/` | Regierungsratsbeschluss betreffend Errichtung eines naturwissenschaftlichen Reservates in der Petribucht, Paradies-Schlatt (RB 450.65) | 1 | oldest version available; current text in force 1998-01-01 |
| `5/512-51/` | Regierungsratsbeschluss betreffend den Vollzug der Verordnung des Bundesrates über die Arbeitsleistung infolge Militärdienstverweigerung (RB 512.51) | 1 | oldest version available; current text in force 1992-08-08 |
| `5/541-1/` | Konkordat über Massnahmen gegen Gewalt anlässlich von Sportveranstaltungen (RB 541.1) | 1 | oldest version available; current text in force 2015-02-01 |
| `5/541-2/` | Verwaltungsvereinbarung zwischen dem Kanton Thurgau und der Schweizerischen Eidgenossenschaft über die Zusammenarbeit zwischen der Kantonspolizei Thurgau und dem Grenzwachtkorps beziehungsweise der Eidgenössischen Zollverwaltung (RB 541.2) | 1 | oldest version available; current text in force 2009-05-01 |
| `5/552-1/` | Interkantonale Vereinbarung über die polizeiliche Zusammenarbeit (RB 552.1) | 1 | oldest version available; current text in force 1977-06-01 |
| `5/552-2/` | Übereinkunft betreffend die Polizeitransporte (RB 552.2) | 1 | oldest version available; current text in force 1989-08-10 |
| `5/552-3/` | Vereinbarung zwischen den Kantonen Thurgau und Zürich über die Ausübung der Autobahnpolizei auf der N 1 und der N 7 (RB 552.3) | 1 | oldest version available; current text in force 1976-08-11 |
| `5/552-5/` | Vereinbarung über die interkantonalen Polizeieinsätze (RB 552.5) | 1 | oldest version available; current text in force 2025-01-01 |
| `5/552-6/` | Vereinbarung zwischen den Kantonen und dem Bund über die Harmonisierung der Informatik in der Strafjustiz (RB 552.6) | 1 | oldest version available; current text in force 2025-07-01 |
| `5/552-11/` | Beschluss des Grossen Rates betreffend den Beitritt des Kantons Thurgau zur Interkantonalen Vereinbarung über die polizeiliche Zusammenarbeit (RB 552.11) | 1 | oldest version available; current text in force 1976-09-27 |
| `5/552-14/` | Vereinbarung über die Errichtung und den Betrieb einer Ostschweizer Polizeischule in Amriswil (RB 552.14) | 1 | oldest version available; current text in force 2006-01-01 |
| `5/554-15/` | Vereinbarung zwischen den Kantonen Appenzell Ausserrhoden, Appenzell Innerrhoden, Glarus, Graubünden, Schaffhausen, St. Gallen und Thurgau sowie der Eidgenössischen Spielbankenkommission über die Zusammenarbeit bei der Verfolgung von Widerhandlungen gegen die eidgenössische Spielbankengesetzgebung (RB 554.15) | 1 | oldest version available; current text in force 2003-01-13 |
| `5/554-511/` | Gastgewerbe- und Alkoholhandelsverordnung (RB 554.511) | 1 | oldest version available; current text in force 2024-01-01 |
| `6/613-3/` | Rahmenvereinbarung für die interkantonale Zusammenarbeit mit Lastenausgleich (RB 613.3) | 1 | oldest version available; current text in force 2007-05-11 |
| `6/641-81/` | Erbschafts- und Schenkungssteuerverordnung (RB 641.81) | 1 | oldest version available; current text in force 2014-01-01 |
| `6/671-1/` | Konkordat zwischen den Kantonen der Schweizerischen Eidgenossenschaft über den Ausschluss von Steuerabkommen (RB 671.1) | 1 | oldest version available; current text in force 1949-10-06 |
| `6/672-1/` | Gegenrechtserklärung mit Deutschland betreffend Steuerbefreiung für Vermächtnisse und Schenkungen (RB 672.1) | 1 | oldest version available; current text in force 1934-06-12 |
| `6/672-2/` | Vereinbarung zwischen dem Schweizerischen Bundesrat und der Regierung der Französischen Republik über die steuerliche Behandlung von Zuwendungen zu ausschliesslich uneigennützigen Zwecken (RB 672.2) | 1 | oldest version available; current text in force 1982-01-05 |
| `6/672-501/` | Vereinbarung zwischen dem Regierungsrat des Kantons Thurgau einerseits und dem Regierungsrat des Kantons Zürich anderseits betreffend Steuerbefreiung für Zuwendungen von der Erbschaftssteuer (RB 672.501) | 1 | oldest version available; current text in force 1926-06-10 |
| `6/672-503/` | Gegenrechtserklärung zwischen den Regierungen der Kantone Thurgau und Luzern betreffend Befreiung von der Erbschaftssteuer (RB 672.503) | 1 | oldest version available; current text in force 1934-03-13 |
| `6/672-509/` | Gegenrechtserklärung zwischen den Regierungsräten der Kantone Thurgau und Zug betreffend Befreiung von der Erbschaftssteuer (RB 672.509) | 1 | oldest version available; current text in force 1933-02-20 |
| `6/672-514/` | Vereinbarung zwischen dem Regierungsrat des Kantons Schaffhausen und dem Regierungsrat des Kantons Thurgau betreffend Befreiung von der Erbschafts- oder Schenkungssteuer auf Zuwendungen für gemeinnützige Zwecke (RB 672.514) | 1 | oldest version available; current text in force 1931-12-21 |
| `6/672-515/` | Gegenrechtsvereinbarung zwischen dem Regierungsrat des Kantons Thurgau und dem Regierungsrat des Kantons Appenzell A. Rh. über die Steuerbefreiung von Zuwendungen für öffentliche, gemeinnützige, wohltätige oder religiöse Zwecke auf dem Gebiete der Erbschafts-, Vermächtnis- und Schenkungssteuern (RB 672.515) | 1 | oldest version available; current text in force 1969-05-06 |
| `6/672-518/` | Gegenrechtsvereinbarung zwischen der Regierung des Kantons Graubünden und dem Regierungsrat des Kantons Thurgau über die Befreiung von Zuwendungen zu öffentlichen, gemeinnützigen oder wohltätigen Zwecken von der Erbschafts- und Schenkungssteuer (RB 672.518) | 1 | oldest version available; current text in force 1958-05-19 |
| `6/672-522/` | Convention de réciprocité entre le Conseil d'Etat du canton de Thurgovie et le Conseil d'Etat du canton de Vaud en matière d'exonération de l'impôt sur les successions et donations (RB 672.522) | 1 | oldest version available; current text in force 1968-06-14 |
| `6/672-523/` | Gegenrechtserklärung zwischen den Regierungen der Kantone Thurgau und Wallis betreffend die Befreiung von der Erbschafts- und Schenkungssteuer (RB 672.523) | 1 | oldest version available; current text in force 1978-08-15 |
| `6/672-524/` | Convention de réciprocité entre le Conseil d'Etat du canton de Thurgovie et le Conseil d'Etat du canton de Neuchâtel en matière d'exonération de l'impôt sur les successions et sur les donations (RB 672.524) | 1 | oldest version available; current text in force 1971-05-28 |
| `6/672-525/` | Gegenrechtsvereinbarung zwischen den Regierungen der Kantone Thurgau und Solothurn betreffend Befreiung von der Erbschafts- und Schenkungssteuer (RB 672.525) | 1 | oldest version available; current text in force 1990-03-13 |
| `6/672-526/` | Gegenrechtsvereinbarung zwischen den Regierungen der Kantone Uri und Thurgau betreffend die Befreiung von der Erbschafts- und Schenkungssteuer (RB 672.526) | 1 | oldest version available; current text in force 1994-05-31 |
| `6/691/` | Interkantonale Vereinbarung über den Salzverkauf in der Schweiz (RB 691) | 1 | oldest version available; current text in force 1975-10-01 |
| `7/700-2/` | Interkantonale Vereinbarung über die Harmonisierung der Baubegriffe (RB 700.2) | 1 | oldest version available; current text in force 2015-05-01 |
| `7/700-4/` | Gesetz über Vereinbarungen zur Milderung finanzieller Härtefälle von raumplanerischen Massnahmen in Kleinsiedlungen (RB 700.4) | 1 | oldest version available; current text in force 2023-04-01 |
| `7/700-11/` | Weisung des Regierungsrates über die Abwicklung von Baugesuchs- und Planungsgeschäften in der kantonalen Verwaltung (RB 700.11) | 1 | oldest version available; current text in force 2026-11-01 |
| `7/708-14/` | Staatsvertrag zwischen dem Kanton Zürich und dem Kanton Thurgau über den Zweckverband Feuerwehr Weinland (RB 708.14) | 1 | oldest version available; current text in force 2014-01-01 |
| `7/720-3/` | Interkantonale Vereinbarung über das öffentliche Beschaffungswesen (RB 720.3) | 1 | oldest version available; current text in force 2022-04-01 |
| `7/720-4/` | Interkantonale Vereinbarung über das öffentliche Beschaffungswesen (RB 720.4) | 1 | oldest version available; current text in force 2010-07-01 |
| `7/720-61/` | Gegenrechtserklärungen betreffend öffentliches Beschaffungswesen (RB 720.61) | 1 | oldest version available; current text in force 1995-04-01 |
| `7/720-111/` | Weisung zum öffentlichen Beschaffungswesen (RB 720.111) | 1 | oldest version available; current text in force 2024-06-01 |
| `7/721-21/` | Übereinkunft betreffend die Korrektion der Goldach bei Horn (RB 721.21) | 1 | oldest version available; current text in force 1891-02-27 |
| `7/721-61/` | Vertrag zwischen den Regierungen der Kantone Thurgau und St. Gallen über den Bau und Betrieb einer zentralen Wasserversorgung durch den Zweckverband Regionalwasserversorgung Mittelthurgau-Süd (RB 721.61) | 1 | oldest version available; current text in force 1974-08-13 |
| `7/721-62/` | Vertrag zwischen den Regierungen der Kantone St. Gallen und Thurgau über den Bau und Betrieb einer Wasserversorgungsanlage in der Gemeinde Niederbüren durch den Zweckverband Pumpwerk Grueben (RB 721.62) | 1 | oldest version available; current text in force 1975-02-11 |
| `7/747-1/` | Regierungsratsbeschluss betreffend Zuständigkeitsordnung zur Verordnung der Internationalen Schiffahrtskommission über die Schiffahrt auf dem Bodensee vom 13. Januar 1976 (RB 747.1) | 1 | oldest version available; current text in force 1998-01-01 |
| `8/810-16/` | Vereinbarung über die Einsetzung der Ethikkommission Ostschweiz (RB 810.16) | 1 | oldest version available; current text in force 2016-06-01 |
| `8/811-32/` | Interkantonale Vereinbarung über die hochspezialisierte Medizin (RB 811.32) | 1 | oldest version available; current text in force 2009-01-01 |
| `8/814-36/` | Interkantonale Vereinbarung über den Zweckverband Gruppenwasserversorgung BHW (RB 814.36) | 1 | oldest version available; current text in force 1993-11-30 |
| `8/814-37/` | Vereinbarung über den Zweckverband Abfallverwertung Bazenheid (RB 814.37) | 1 | oldest version available; current text in force 1986-04-01 |
| `8/814-042/` | Regierungsratsbeschluss betreffend Festlegung eines Einzugsgebietes nach Art. 18 TVA und § 10 AbfallG für die Kehrichtverbrennungsanlage Weinfelden (RB 814.042) | 1 | oldest version available; current text in force 1996-10-01 |
| `8/814-82/` | Vereinbarung über die gemeinsame Koordination Vollzug Chemikalienrecht Ostschweiz und Fürstentum Liechtenstein (RB 814.82) | 1 | oldest version available; current text in force 2025-01-01 |
| `8/814-311/` | Regierungsratsbeschluss über Beiträge an gemeinsam benützte Abwässerkanäle von Gemeinden (RB 814.311) | 1 | oldest version available; current text in force 1965-07-01 |
| `8/814-321/` | Vereinbarung zwischen den Kantonen Thurgau und St. Gallen über den Bau und Betrieb einer zentralen Abwasserreinigungsanlage durch den Abwasserverband Aachtal (RB 814.321) | 1 | oldest version available; current text in force 1970-09-21 |
| `8/814-322/` | Vereinbarung zwischen den Kantonen Thurgau und St. Gallen über den Bau und Betrieb einer zentralen Abwasserreinigungsanlage durch den Abwasserverband Oberes Murgtal (RB 814.322) | 1 | oldest version available; current text in force 1971-02-16 |
| `8/814-323/` | Vereinbarung zwischen den Kantonen Thurgau und St. Gallen über den Bau und Betrieb einer gemeinsamen zentralen Abwasserreinigungsanlage (RB 814.323) | 1 | oldest version available; current text in force 1967-02-07 |
| `8/814-324/` | Interkantonale Vereinbarung über den Abwasserverband Thurau (RB 814.324) | 1 | oldest version available; current text in force 2024-02-24 |
| `8/814-325/` | Vereinbarung über Bau und Betrieb der gemeinsamen zentralen Abwasserreinigungsanlage Niederbüren (RB 814.325) | 1 | oldest version available; current text in force 1979-05-29 |
| `8/814-331/` | Vertrag zwischen den Regierungen der Kantone Schaffhausen und Thurgau über den Bau und Betrieb einer gemeinsamen zentralen Abwasserreinigungsanlage (RB 814.331) | 1 | oldest version available; current text in force 1969-11-03 |
| `8/814-342/` | Staatsvertrag zwischen den Regierungen der Kantone Thurgau und Zürich über den Bau und Betrieb einer gemeinsamen Kläranlage durch die Ortsgemeinde Oberneunforn sowie die politischen Gemeinden Ossingen und Truttikon (RB 814.342) | 1 | oldest version available; current text in force 1974-08-27 |
| `8/814-343/` | Staatsvertrag zwischen den Regierungen der Kantone Thurgau und Zürich über den Bau und Betrieb einer gemeinsamen Kläranlage durch die Ortsgemeinde Niederneunforn sowie die politische Gemeinde Altikon (RB 814.343) | 1 | oldest version available; current text in force 1978-08-22 |
| `8/814-344/` | Staatsvertrag zwischen den Regierungen der Kantone Thurgau und Zürich über den Bau und Betrieb einer gemeinsamen Abwasserreinigungsanlage durch die Politischen Gemeinden Aadorf, Eschlikon, Bichselsee-Balterswil sowie der Gemeinde Hagenbuch (RB 814.344) | 1 | oldest version available; current text in force 1999-02-03 |
| `8/831-19/` | Regierungsratsbeschluss betreffend die Leistung von Teilzahlungen an die Beiträge der Gemeinden für die AHV/IV und EL (RB 831.19) | 1 | oldest version available; current text in force 1971-12-23 |
| `8/831-41/` | Interkantonale Vereinbarung über die BVG- und Stiftungsaufsicht der Kantone Zürich, Glarus, Schaffhausen, Appenzell Ausserrhoden, Appenzell Innerrhoden, St. Gallen, Graubünden, Thurgau und Tessin (RB 831.41) | 1 | oldest version available; current text in force 2026-01-01 |
| `8/832-40/` | Ostschweizer Spitalvereinbarung (RB 832.40) | 1 | oldest version available; current text in force 2019-01-01 |
| `8/832-60/` | Interkantonale Vereinbarung über die kantonalen Beiträge an die Spitäler zur Finanzierung der ärztlichen Weiterbildung und deren Ausgleich unter den Kantonen (RB 832.60) | 1 | oldest version available; current text in force 2023-01-01 |
| `8/836-3/` | Vereinbarung zwischen den Kantonen St. Gallen und Thurgau über den Anschluss von Filialen und Betriebsstätten an die Familienausgleichskasse einer im anderen Kanton gelegenen Hauptniederlassung (RB 836.3) | 1 | oldest version available; current text in force 1964-04-01 |
| `8/837-15/` | Richtlinien für die Gewährung von Finanzierungshilfen im Sinne von § 15 des Gesetzes über Massnahmen gegen die Arbeitslosigkeit und zur Standortförderung (RB 837.15) | 1 | oldest version available; current text in force 1993-06-08 |
| `8/850-6/` | Interkantonale Vereinbarung für soziale Einrichtungen (RB 850.6) | 1 | oldest version available; current text in force 2020-06-01 |
| `8/850-8/` | Vereinbarung über das Rehabilitationszentrum für Drogenabhängige Lutzenberg (Drogenheim) (RB 850.8) | 1 | oldest version available; current text in force 1982-07-01 |
| `9/908-1/` | Vereinbarung über ein gemeinsames gesamtwirtschaftliches Entwicklungskonzept für die Region Zürcher Berggebiet (RB 908.1) | 1 | oldest version available; current text in force 1977-08-16 |
| `9/921-141/` | Forstliche Planungsvorschriften des Departementes für Bau und Umwelt (RB 921.141) | 1 | oldest version available; current text in force 2026-01-01 |
| `9/922-14/` | Vereinbarung zwischen den Kantonen Zürich und Thurgau über die Ausübung der Jagd im Grenzbereich (RB 922.14) | 1 | oldest version available; current text in force 1978-04-08 |
| `9/922-15/` | Vereinbarung zwischen den Kantonen St. Gallen und Thurgau über die Ausübung der Jagd im Grenzbereich (RB 922.15) | 1 | oldest version available; current text in force 1978-04-08 |
| `9/922-131/` | Verfügung des Departementes für Justiz und Sicherheit betreffend Anerkennung gleichwertiger Jägerprüfungen anderer Kantone und des Auslandes (RB 922.131) | 1 | oldest version available; current text in force 2003-01-01 |
| `9/923-2/` | Interkantonale Vereinbarung zwischen den Kantonen Thurgau und St. Gallen über die Fischerei in den Grenzgewässern (RB 923.2) | 1 | oldest version available; current text in force 1996-01-01 |
| `9/935-5/` | Gesamtschweizerisches Geldspielkonkordat (RB 935.5) | 1 | oldest version available; current text in force 2021-01-01 |
| `9/935-56/` | Interkantonale Vereinbarung betreffend die gemeinsame Durchführung von Geldspielen (RB 935.56) | 1 | oldest version available; current text in force 2021-01-01 |
| `9/946-5/` | Interkantonale Vereinbarung zum Abbau technischer Handelshemmnisse (RB 946.5) | 1 | oldest version available; current text in force 2003-04-08 |
| `9/954-4/` | Vertrag zwischen den Kantonen Aargau, Glarus, Zürich, St. Gallen, Thurgau, Schaffhausen, Schwyz, Appenzell A. Rh. und Zug betreffend Gründung der Gesellschaft der Nordostschweizerischen Kraftwerke A.G. (RB 954.4) | 1 | oldest version available; current text in force 1914-04-22 |

## Source

The RB (systematic collection) of the canton, published by the canton at <https://www.rechtsbuch.tg.ch/>. For each act it gives every consolidated version it holds, with the day each version took effect, and a change table listing each amendment: its decision date, the day it took effect, the provision it touched and its entry in the chronological collection (ABl). The current textual pages of 38 separately published PDF annexes are included. The annexes for RB 640.1, 413.224 and 413.226, and identified normative maps, charts and other figures, remain outside this text record.

## Dates

- Each commit is dated at **noon, Europe/Zurich, on the day the version took effect**, as the collection gives it ("in Kraft seit / von"). The decision date of each amending act is the `Enacted:` trailer.
- An act's first commit is its oldest version in the collection. It is credited to the act as enacted only when the change table shows no amendment in force before it; otherwise it is the "oldest version available", naming the earlier amendments.
- Versions that take effect after the retrieval day are on the `zukunft` branch, never merged into `main`.
- `--before="YYYY-MM-DD"` alone uses your clock's time of day; use `T23:59:59Z` or `tools/on.py`.

## Files

`<act>/art-005.md` is Art. 5 (or § 5), `art-005a.md` Art. 5a; `ingress.md` holds the title, date and preamble; `gliederung.md` the section headings; `schluss.md` the closing formula and signatures. One paragraph or list item per line. Amendment markers (`*`), footnote numbers and the "Stand" date are left out.

## How it is checked

- Every version of every act is read back from git on the day it took effect and on the day before (`tools/check_repo.py`); both must match `corpus.json`.
- The letters and digits of every version equal those of the canton's own text of that version, and every article's text appears in it in order.
- Health checks: no merge commits, commit dates never go backwards, nothing dated in the future, and every commit's trailers parse.

## What "author" means

The author of a commit is the amending act, named by its entry in the chronological collection (ABl), with an e-mail address that cannot exist (`<act key>@www.rechtsbuch.tg.ch.invalid`). Where one version holds changes by several amending acts and the change table does not say which provision each one touched, the commit names them all. The committer is always Lexifina.

## Limits

This is not an official publication. The binding text is the one the canton publishes as binding (its chronological collection, or its systematic collection where cantonal law makes that binding). The history starts with the oldest consolidated version the collection holds for each act, which for many acts is later than the act's enactment. Only the acts listed above are included.
