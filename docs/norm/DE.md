# Einleitung

## Zweck und Zielsetzung

Swiss Inv ist ein Datenstandard zur harmonisierten Erfassung und Beschreibung von Bauteilen mit Wiederverwendungspotenzial sowie zum Austausch der zugehörigen Informationen. Ziel ist es, eine gemeinsame Datengrundlage für die verschiedenen Akteurinnen und Akteure im Wiederverwendungsprozess zu schaffen. Dadurch sollen Informationen zu Bauteilen einfacher erfasst, weitergegeben und in unterschiedlichen digitalen Anwendungen genutzt werden können.

## Geltungsbereich und Zielgruppen

Der Swiss Inv behandelt insbesondere die Erfassung von Re-Use-Bauteilen im Rahmen des Wiederverwendungs-Audits und die Anforderungen an den Austausch der dabei erhobenen Informationen. Weitere Prozessschritte der Wiederverwendung, insbesondere Vermittlung, Logistik, Planung und Dokumentation, werden durch einzelne harmonisierte Datenfelder berücksichtigt, jedoch nicht umfassend methodisch geregelt.

Das Dokument richtet sich an alle Akteurinnen, die Informationen zu Re-Use-Bauteilen erheben, bearbeiten, prüfen, verwalten oder weitergeben. Dazu gehören insbesondere Auftraggebende, Wiederverwendungs-Auditorinnen, Planende, Bauteilbörsen sowie Entwicklerinnen und Betreiberinnen von Vermittlungsplattformen und anderen digitalen Anwendungen.

## Aufbau und Anwendung des Dokuments

Das Dokument umfasst die Definition der Leistung «Wiederverwendungs-Audit», Anforderungen an digitale Schnittstellen sowie ein Datenfeldverzeichnis. Das übergreifende Format zwischen diesen Anwendungsbereichen ist der Bauteilpass.

## Weiterentwicklung

Mit Swiss Inv 2.0 wird die 2024 publizierte Datenstruktur weiterentwickelt. Im Zentrum der aktuellen Überarbeitung stehen die Harmonisierung des Wiederverwendungs-Audits, die Überarbeitung des Datenfeldverzeichnisses sowie Anforderungen an digitale Anwendungen.

Die in diesem Dokument verwendeten Begriffe und Definitionen entsprechen dem aktuellen fachlichen Verständnis und können im Zuge der Weiterentwicklung von Swiss Inv sowie aufgrund künftiger normativer und regulatorischer Vorgaben angepasst werden.

# Bauteilpass und Datenkontinuität

Ein **Bauteilpass** bezeichnet im Kontext von Swiss Inv einen strukturierten Datensatz zu einem Bauteil oder zusammengefassten Bauteilen. Die Informationen können Daten, Fotos und Anhänge umfassen, die für den Wiederverwendungsprozess relevant sind: von der Erfassung in Quellobjekten über Vermittlung und Logistik bis hin zur Planung, Auswertung und Dokumentation in Zielobjekten. Die Informationen der Bauteilpässe sollen dabei durch die Zuständigen der jeweiligen Prozessschritte der Wiederverwendung weiterverwendet und angepasst werden können.

Die Gliederung und Betrachtungsebene von Bauteilen, die in einem Bauteilpass zusammengefasst werden, ist durch den Swiss Inv bisher nicht einheitlich vorgegeben. Sie sind nach dem jeweiligen Prozessschritt sowie nach Komplexität und Umfang der betrachteten Bauteile zu wählen. So können Informationen beispielsweise für einzelne Bauteile, Gruppen identischer Bauteile oder gröbere Gliederungen zusammengefasst werden. Eine Änderung der Gliederung oder Betrachtungsebene kann im Verlauf des Wiederverwendungsprozesses sinnvoll sein.

Swiss Inv legt bisher einen Schwerpunkt auf die Harmonisierung der Bauteilerfassung durch das Wiederverwendungs-Audit und den Kerndatensatz des Datenfeldverzeichnisses. Weitere Prozessschritte sind bisher nur punktuell durch harmonisierte Datenfelder berücksichtigt. Die Weitergabe und möglichst langfristige Zugänglichkeit der Informationen sowie die geteilte Autorinnenschaft der beteiligten Akteurinnen sollen die Nutzung der Bauteilpässe über den gesamten Wiederverwendungsprozess hinweg unterstützen. Swiss Inv regelt weder die Verpflichtung zur Bereitstellung oder Vertraulichkeit von Daten noch Fragen der Datenhoheit und Haftung.

Während der Digital Product Passport (DPP) feste Anforderungen an Informationsumfang und -qualität stellt, die Betrachtungsebene Bauprodukt fokussiert sowie Zugriffsrechte vorschreibt, können im Bauteilpass Gliederung, Betrachtungsebene, Umfang, Qualität und Zugänglichkeit der Informationen zu Bauteilen je nach Fortschritt, Ressourcen und Komplexität des Wiederverwendungsprozesses durch die beteiligten Akteurinnen flexibel festgelegt werden.

Die Definition des Begriffs «Bauteilpass» kann im Zuge der Weiterentwicklung des Swiss Inv und insbesondere aufgrund künftiger regulatorischer Vorgaben, beispielsweise durch den SIA, angepasst werden.

# Wiederverwendungs-Audit

<!-- Die Tabellen zwischen GENERIERT:START und GENERIERT:ENDE erzeugt tools/build.py aus data/core/audits/. Dort ändern, nicht hier. Der übrige Text wird von Hand gepflegt. -->
## Zweck und Umfang

Das Wiederverwendungs-Audit dient der Aufnahme von bestehenden Bauteilen, welche von einem Umbau oder Rückbau betroffen sind und für eine Wiederverwendung geprüft werden sollen.

In einem Bericht werden dazu Projekt-, Gebäude- und Bauteildaten erfasst. Diese Daten sollen die Grundlage für die Auswahl bilden, für welche Bauteile eine Vermittlung an interne oder externe Abnehmerinnen angestrebt werden soll.

Bei Bedarf kann eine zweistufige Erfassung gewählt werden. Die Stufe I ist eine Grobeinschätzung dazu, ob die betrachtete Bausubstanz sich für eine Wiederverwendung und damit für eine vertiefte Aufnahme in Stufe II eignet. Es wird ausserdem eingegrenzt, für welche Bauteilgruppen eine vertiefte Aufnahme in Stufe II empfohlen wird.

Die Stufe II ist eine vertiefte Aufnahme der Bauteile. Sie kann aufbauend auf die Empfehlung in Stufe I oder ohne Vorprüfung gewählt werden. Die Stufe II hat das Ziel, geeignete Bauteile für eine Vermittlung an Abnehmerinnen auszuwählen.

## Betrachtungsebene und Strukturierung

Für die Gliederung des Wiederverwendungs-Audits ist festzulegen, wie das Vorhaben in Projekte, Gebäude und Bauteilinventare gegliedert wird.

Zunächst sollte der Perimeter der betroffenen Bausubstanz inklusive des umliegenden Aussenraums sowie ggf. Bauetappen möglichst präzise kommuniziert werden.

Eine Zusammenfassung mehrerer Gebäude zu einem Projekt ist zum Beispiel dann sinnvoll, wenn die Gebäude in einem gemeinsamen Zeitraum rück- oder umgebaut werden und ein gemeinsames Bauteilinventar objektübergreifend betrachtet werden kann.

Für jedes Projekt sind die Projektdaten und -beteiligten nach den [Datenfeldern Projekt](../dictionary/DE.md#datenfelder-projekt) einmalig zu erfassen.

Für alle Gebäude eines Projekts sind die Gebäudedaten nach den [Datenfeldern Quellobjekte](../dictionary/DE.md#datenfelder-quellobjekte) zu erfassen. Bei zum Beispiel baugleichen oder verbundenen Gebäuden können diese zusammengefasst und einmalig angegeben werden. Angaben zu den Koordinaten sind kein Pflichtfeld.

Der Umfang der Erfassung von Bauteildaten unterscheidet sich in Stufe I und II des Wiederverwendungs-Audits und kann den nachfolgenden Abschnitten entnommen werden. Die Gliederung und Betrachtungsebenen der Bauteile werden durch den Swiss Inv nicht vorgegeben. Weitere Informationen können dem Kapitel «Bauteilpass und Datenkontinuität» entnommen werden.

## Wiederverwendungs-Audit Stufe I: Ziel und Vorgehen

Das Wiederverwendungs-Audit Stufe I dient der überschlägigen Einschätzung des Wiederverwendungspotenzials des Bauteilinventars eines Quellobjekts. Es ermöglicht eine erste Beurteilung, ob und in welchem Umfang eine vertiefte Untersuchung sinnvoll ist. Dabei sollen insbesondere die für eine vertiefte Untersuchung relevanten Bauteilgruppen eingegrenzt werden. Für eine bedarfsgerechte Aufnahme sollten der Auftragnehmerin vor der Begehung die Ziele der Auftraggeberin sowie der Perimeter der vom Rückbau betroffenen Bausubstanz mitgeteilt werden.

Nach Abschluss des Audits erhält die Auftraggeberin einen Bericht, der als Entscheidungsgrundlage für folgende Fragen dient:

- Soll für das untersuchte Quellobjekt ein Wiederverwendungs-Audit Stufe II durchgeführt werden?
- Welche Bauteilgruppen sollen im Rahmen des Wiederverwendungs-Audits Stufe II vertieft erfasst und beurteilt werden?

Nach Abschluss des Berichts sollten die Ergebnisse mit den Zielen und Ressourcen der Auftraggeberin abgestimmt werden, um Entscheide für das weitere Vorgehen zu treffen.

## Wiederverwendungs-Audit Stufe I: Format und Umfang

Das Wiederverwendungs-Audit Stufe I umfasst folgende Abschnitte:

- Projektdaten: Angaben zum Projekt und zu Projektbeteiligten
- Einleitung: Projektbeschrieb, Ziele, Termine, Perimeter, Grundlagen (z. B. Pläne / Schadstoffbericht) sowie Vorgehen der Auftragnehmerin
- Gebäudedaten: Angaben zu den betrachteten Quellobjekten
- Bauteilinventar: Groberfassung der Bauteile in Bauteilgruppen inklusive der jeweiligen Empfehlung für oder gegen eine vertiefte Aufnahme pro Bauteilgruppe
- Fazit: Empfehlung für oder gegen ein Wiederverwendungs-Audit Stufe II der betrachteten Quellobjekte inklusive einer Begründung

Das Format der Abgabe ist zwischen Auftraggeberin und Auftragnehmerin abzustimmen. Empfohlen wird eine Abgabe des gesamten Berichts als PDF.

Die Projekt- und Gebäudedaten sind gemäss Abschnitt «Betrachtungsebene und Strukturierung» zu erfassen. Für Projekt und Quellobjekte sind mindestens die Informationen der folgenden Tabelle zu erfassen.

<!-- GENERIERT:START profil=stage-1 bereich=projekt -->
**Tabelle: Zu erfassende Informationen zu Projekt und Quellobjekten im Wiederverwendungs-Audit Stufe I**

| Information | Verpflichtung | Datenfeld | Key | Format |
| --- | --- | --- | --- | --- |
| Projektname | Muss | Projektname | `projectName` | Freitext (einzeilig) |
| Eigentümerin, Auftraggeberin und Auftragnehmerin | Muss | Eigentümerin | `projectOwner` | Kontakt |
|  |  | Auftraggeberin | `projectAuditClient` | Kontakt |
|  |  | Auftragnehmerin | `projectAuditor` | Kontakt |
| Adresse des Quellobjekts | Muss | Strasse | `donorBuildingStreet` | Freitext (einzeilig) |
|  |  | Hausnummer | `donorBuildingHouseNumber` | Freitext (einzeilig) |
|  |  | Postleitzahl | `donorBuildingPostalCode` | Postleitzahl |
|  |  | Ort | `donorBuildingCity` | Freitext (einzeilig) |
| Land des Quellobjekts | Sollte | Land | `donorBuildingCountry` | Ländercode nach ISO 3166 |
| Gebäudedaten nach GWR und Bauweise | Sollte | Bauwerksklasse | `donorBuildingGklas` | Auswahlliste |
|  |  | Nutzungsart | `donorBuildingGkat` | Auswahlliste |
|  |  | Bauperiode | `donorBuildingGbaup` | Auswahlliste |
|  |  | Bauweise | `donorBuildingConstructionType` | Auswahlliste |
|  |  | Baujahr | `donorBuildingGbauj` | JJJJ |
|  |  | Gebäudevolumen | `donorBuildingGvol` | Zahlenwert [m³] |
|  |  | Geschossfläche | `donorBuildingGarea` | Zahlenwert [m²] |
|  |  | Anzahl Vollgeschosse | `donorBuildingGastw` | Zahlenwert |
<!-- GENERIERT:ENDE -->

Da die Gliederung und die im Bauteilinventar erfassten Informationen im Wiederverwendungs-Audit Stufe I überschlägig sind, werden die Datensätze für die jeweils zusammengefassten Bauteile im Folgenden **Bauteilgruppe** statt Bauteilpass genannt.

Für jede Bauteilgruppe sind mindestens die Informationen zu erfassen, welche in der folgenden Tabelle in der Spalte «Verpflichtung» als «Muss» ausgewiesen sind. In der Spalte «Datenfeld» werden geeignete Datenfelder aus den [Datenfeldern Re-Use-Bauteile](../dictionary/DE.md#datenfelder-re-use-bauteile) empfohlen, die für die Angaben der Informationen genutzt werden sollten.

Die **Mengenangabe** der Bauteilgruppen kann überschlägig als Bereich angegeben werden. Um die Maschinenlesbarkeit der unteren und oberen Bereichsgrenzen zu gewährleisten, müssen die Datenfelder «Menge (min)» und «Menge (max)» als Zahlenwerte angegeben werden. Eine geprüfte Mengenangabe kann ausgewiesen werden, indem dieselbe Menge in beide Datenfelder eingetragen wird.

Eine **Bewertung der Schadstoffbelastung** für die Wiederverwendung ist nicht Teil der Mindestanforderungen an Wiederverwendungs-Audits Stufe I. Die Auftragnehmerin muss im Datenfeld «Schadstoffgutachten» angeben, ob für das Quellobjekt der Bauteilgruppe ein Schadstoffgutachten vorliegt. Weiterführende Angaben zur Verfasserin und zum Datum des Schadstoffgutachtens sowie zur Art und zum Grad der Schadstoffbelastung sind optional. Die Auswirkungen eines Schadstoffgutachtens für die Wiederverwendung eines Bauteils dürfen nur durch Schadstofffachpersonen interpretiert werden.

**Weitere Eigenschaften** der Bauteilgruppen sollen als Text im Datenfeld «Weitere Informationen» oder in geeigneten sonstigen Datenfeldern erfasst werden. Für einen optimierten Datenaustausch sind hierfür standardisierte Datenfelder aus dem Datenfeldverzeichnis zu bevorzugen.

<!-- GENERIERT:START profil=stage-1 bereich=bauteile -->
**Tabelle: Zu erfassende Informationen pro Bauteilgruppe im Wiederverwendungs-Audit Stufe I**

| Information | Verpflichtung | Datenfeld | Key | Format |
| --- | --- | --- | --- | --- |
| Kurze Bezeichnung | Muss | Bezeichnung | `name` | Freitext (einzeilig) |
| eBKP-H | Muss | eBKP-H Code | `ebkphCode` | Auswahlliste |
|  |  | eBKP-H Bezeichnung | `ebkphLabel` | Freitext (einzeilig) |
| Menge, ggf. überschlägig inkl. Ausweisung der Ungenauigkeit | Muss | Menge (min) | `quantityMin` | Zahlenwert |
|  |  | Menge (max) | `quantityMax` | Zahlenwert |
|  |  | Einheit | `unit` | Auswahlliste |
| Mindestens eine Materialkategorie | Muss | Materialkategorie | `material` | Auswahlliste (Mehrfachauswahl) |
| Weitere Informationen | Sollte | Weitere Informationen | `details` | Freitext (mehrzeilig) |
| Liegt ein Schadstoffgutachten vor? | Muss | Schadstoffgutachten | `pollutantReport` | Auswahlliste |
| Empfehlung für oder gegen eine vertiefte Aufnahme | Muss | Empfehlung Detailaufnahme | `recommendationDetailedAssessment` | Auswahlliste |
<!-- GENERIERT:ENDE -->

Ausführungen zu Definitionen und Formatierungen der Datenfelder sind dem [Datenfeldverzeichnis](../dictionary/DE.md) zu entnehmen.

## Wiederverwendungs-Audit Stufe II: Ziel und Vorgehen

Das Wiederverwendungs-Audit Stufe II dient der Vorbereitung für eine Vermittlung der Bauteile an interne oder externe Abnehmerinnen. Für eine bedarfsgerechte Aufnahme sollten der Auftragnehmerin vor der Begehung die Ziele der Auftraggeberin sowie der Perimeter der betroffenen Bausubstanz mitgeteilt werden.

Nach Abschluss des Audits erhält die Auftraggeberin einen Bericht mit einem Bauteilinventar, anhand dessen ausgewählt werden kann, welche Bauteile für eine Vermittlung sichtbar gemacht werden sollen. Die erfassten Informationen sollen dabei mindestens für eine informelle Bedarfsabklärung bei potenziellen Abnehmerinnen weiterverwendet werden können. Abhängig von den Vermittlungsstrategien und -kanälen können ergänzende Detailabklärungen zu Bauteilen anfallen.

Die Erarbeitung der Vermittlungsstrategien, die Verwaltung der Vermittlungskanäle sowie ergänzende Abklärungen für die Vermittlung sind nicht Teil des Wiederverwendungs-Audits Stufe II. Diese aufbauenden Dienstleistungen sind nicht durch den Swiss Inv standardisiert.

Nach Abschluss des Berichts sollten die Ergebnisse mit den Zielen und Ressourcen der Auftraggeberin abgestimmt werden, um Entscheide für das weitere Vorgehen zu treffen.

## Wiederverwendungs-Audit Stufe II: Format und Umfang

Das Wiederverwendungs-Audit Stufe II umfasst folgende Abschnitte:

- Projektdaten: Angaben zum Projekt und zu Projektbeteiligten
- Einleitung: Projektbeschrieb, Ziele, Termine, Perimeter, Grundlagen (z. B. Pläne / Schadstoffbericht) sowie Vorgehen der Auftragnehmerin
- Gebäudedaten: Angaben zu den betrachteten Quellobjekten
- Bauteilinventar: Vertiefte Aufnahme aller Bauteile in Bauteilpässen inklusive der jeweiligen Empfehlung für oder gegen eine Vermittlung pro Bauteilpass
- Fazit: Zusammenfassung der Ergebnisse

Das Format der Abgabe ist zwischen Auftraggeberin und Auftragnehmerin abzustimmen. Empfohlen wird eine Abgabe des gesamten Berichts als PDF, ein tabellarisches Datenformat des erfassten Bauteilinventars und die Bilddateien zu Gebäuden und Bauteilen.

Die Projekt- und Gebäudedaten sind gemäss Abschnitt «Betrachtungsebene und Strukturierung» zu erfassen. Für Projekt und Quellobjekte sind mindestens die Informationen der folgenden Tabelle zu erfassen.

<!-- GENERIERT:START profil=stage-2 bereich=projekt -->
**Tabelle: Zu erfassende Informationen zu Projekt und Quellobjekten im Wiederverwendungs-Audit Stufe II**

| Information | Verpflichtung | Datenfeld | Key | Format |
| --- | --- | --- | --- | --- |
| Projektname | Muss | Projektname | `projectName` | Freitext (einzeilig) |
| Eigentümerin, Auftraggeberin und Auftragnehmerin | Muss | Eigentümerin | `projectOwner` | Kontakt |
|  |  | Auftraggeberin | `projectAuditClient` | Kontakt |
|  |  | Auftragnehmerin | `projectAuditor` | Kontakt |
| Adresse des Quellobjekts | Muss | Strasse | `donorBuildingStreet` | Freitext (einzeilig) |
|  |  | Hausnummer | `donorBuildingHouseNumber` | Freitext (einzeilig) |
|  |  | Postleitzahl | `donorBuildingPostalCode` | Postleitzahl |
|  |  | Ort | `donorBuildingCity` | Freitext (einzeilig) |
| Land des Quellobjekts | Sollte | Land | `donorBuildingCountry` | Ländercode nach ISO 3166 |
| Gebäudedaten nach GWR und Bauweise | Sollte | Bauwerksklasse | `donorBuildingGklas` | Auswahlliste |
|  |  | Nutzungsart | `donorBuildingGkat` | Auswahlliste |
|  |  | Bauperiode | `donorBuildingGbaup` | Auswahlliste |
|  |  | Bauweise | `donorBuildingConstructionType` | Auswahlliste |
|  |  | Baujahr | `donorBuildingGbauj` | JJJJ |
|  |  | Gebäudevolumen | `donorBuildingGvol` | Zahlenwert [m³] |
|  |  | Geschossfläche | `donorBuildingGarea` | Zahlenwert [m²] |
|  |  | Anzahl Vollgeschosse | `donorBuildingGastw` | Zahlenwert |
| EGID und EGRID | Muss | EGID | `donorBuildingEgid` | Freitext (einzeilig) |
|  |  | EGRID | `donorBuildingEgrid` | Freitext (einzeilig) |
| Erschliessung | Muss | Erschliessung | `donorBuildingAccess` | Freitext (mehrzeilig) |
<!-- GENERIERT:ENDE -->

Für jeden Bauteilpass sind mindestens die Informationen zu erfassen, welche in der folgenden Tabelle in der Spalte «Verpflichtung» als «Muss» ausgewiesen sind. In der Spalte «Datenfeld» werden geeignete Datenfelder aus den [Datenfeldern Re-Use-Bauteile](../dictionary/DE.md#datenfelder-re-use-bauteile) empfohlen, die für die Angaben der Informationen genutzt werden sollten.

Die **Menge** der Bauteile soll präzise angegeben werden. Eine geprüfte Mengenangabe kann ausgewiesen werden, indem in «Menge (min)» und «Menge (max)» derselbe Wert angegeben wird.

Eine **Bewertung der Schadstoffbelastung** für die Wiederverwendung der Bauteile ist nicht Teil der Mindestanforderungen an Wiederverwendungs-Audits Stufe II. Die Auftragnehmerin muss jeweils im Bauteilpass im Datenfeld «Schadstoffgutachten» angeben, ob für die betroffenen Bauteile eine Beurteilung der Schadstoffbelastung durch ein Schadstoffgutachten vorliegt. Weiterführende Angaben zur Verfasserin und zum Datum des Schadstoffgutachtens sowie zur Art und zum Grad der Schadstoffbelastung sind optional. Die Auswirkungen eines Schadstoffgutachtens für die Wiederverwendung eines Bauteils dürfen nur durch Schadstofffachpersonen interpretiert werden.

Zu jedem Bauteilpass muss mindestens ein **Titelfoto** hinterlegt werden. Zusätzlich sollten mindestens zwei weitere Fotos erstellt werden, welche hilfreiche Informationen zu Details oder Übersichten ergänzen. Eine Zuordnung der Fotos oder der weiteren Anhänge zu den entsprechenden Bauteilpässen sollte durch eine geeignete Dateibeschriftung gewährleistet sein.

Neben den Pflichtfeldern können **weitere Eigenschaften** in geeigneten zusätzlichen Datenfeldern erfasst werden. Für einen optimierten Datenaustausch sind hierfür standardisierte Datenfelder aus dem Datenfeldverzeichnis zu bevorzugen.

<!-- GENERIERT:START profil=stage-2 bereich=bauteile -->
**Tabelle: Zu erfassende Informationen pro Bauteilpass im Wiederverwendungs-Audit Stufe II**

| Information | Verpflichtung | Datenfeld | Key | Format |
| --- | --- | --- | --- | --- |
| Kurze Bezeichnung | Muss | Bezeichnung | `name` | Freitext (einzeilig) |
| Bauteil-ID | Muss | Bauteil-ID | `componentId` | Freitext (einzeilig) |
| eBKP-H | Muss | eBKP-H Code | `ebkphCode` | Auswahlliste |
|  |  | eBKP-H Bezeichnung | `ebkphLabel` | Freitext (einzeilig) |
| Verortung im Quellobjekt | Sollte | Verortung im Quellobjekt | `positionInDonorBuilding` | Freitext (mehrzeilig) |
| Präzise Mengenangabe | Muss | Menge (min) | `quantityMin` | Zahlenwert |
|  |  | Menge (max) | `quantityMax` | Zahlenwert |
|  |  | Einheit | `unit` | Auswahlliste |
| Aussenmasse des Bauteils oder relevante kategoriespezifische Dimensionen | Muss | Aussenmass Höhe | `dimensionZ` | Zahlenwert [cm] |
|  |  | Aussenmass Breite | `dimensionY` | Zahlenwert [cm] |
|  |  | Aussenmass Tiefe / Länge | `dimensionX` | Zahlenwert [cm] |
|  |  | Freie Dimensionsangaben | `dimensionNotes` | Freitext (mehrzeilig) |
| Mindestens eine Materialkategorie | Muss | Materialkategorie | `material` | Auswahlliste (Mehrfachauswahl) |
| Weitere Materialangaben | Muss | Zusatzinformation Material | `materialNotes` | Freitext (mehrzeilig) |
| Weitere Informationen | Sollte | Weitere Informationen | `details` | Freitext (mehrzeilig) |
| Liegt ein Schadstoffgutachten vor? | Muss | Schadstoffgutachten | `pollutantReport` | Auswahlliste |
| Bewertung des Zustands | Muss | Visueller Zustand | `visualCondition` | Auswahlliste |
|  |  | Funktionaler Zustand | `functionalCondition` | Auswahlliste |
| Einschätzung des Demontageaufwands | Muss | Demontageaufwand | `demountability` | Auswahlliste |
| Empfehlung für oder gegen eine Vermittlung | Muss | Empfehlung Vermittlung | `recommendationDistribution` | Auswahlliste |
| Begründung der Empfehlung | Sollte | Erläuterung der Empfehlung | `recommendationNotes` | Freitext (mehrzeilig) |
| Titelfoto des Bauteils | Muss | Bilddateien und andere Anhänge sind nicht im tabellarischen Datenformat enthalten, sondern separat abzugeben |  |  |
| Mindestens zwei weitere Übersichts- oder Detailfotos | Sollte | Bilddateien und andere Anhänge sind nicht im tabellarischen Datenformat enthalten, sondern separat abzugeben |  |  |
<!-- GENERIERT:ENDE -->

Ausführungen zu Definitionen und Formatierungen der Datenfelder sind dem [Datenfeldverzeichnis](../dictionary/DE.md) zu entnehmen.

# Anforderungen an digitale Schnittstellen

## Zweck und Geltungsbereich

Die Anforderungen an digitale Schnittstellen beschreiben die Voraussetzungen für einen standardisierten Datenaustausch zwischen unterschiedlichen digitalen Applikationen sowie zwischen den am Wiederverwendungsprozess beteiligten Akteurinnen.

Angestrebt ist ein durchgängiger Datenfluss entlang des gesamten Re-Use-Prozesses: von der Erfassung von Re-Use-Bauteilen in Quellobjekten über die Vermittlung und Logistik bis zur Planung und Dokumentation in Zielobjekten.

Der Swiss Inv legt bisher einen Schwerpunkt auf die Harmonisierung der Erfassung von Re-Use-Bauteilen durch das Wiederverwendungs-Audit und den zugehörigen Kerndatensatz. Weitere Prozessschritte wie Vermittlung, Logistik und Dokumentation sind im Datenfeldverzeichnis erst teilweise durch harmonisierte Datenfelder berücksichtigt.

Die Anforderungen können im Zuge der Weiterentwicklung des Swiss Inv und digitaler Standards sowie regulatorischer Vorgaben angepasst werden. Dies betrifft insbesondere die Entwicklung von Digital Product Passports (DPP) sowie die Integration in BIM.

## Mindestanforderungen und weiterführende Empfehlungen

Eine digitale Applikation darf eine Datenschnittstelle als «Swiss Inv kompatibel» bezeichnen, wenn sie die Mindestanforderungen aus der folgenden Tabelle erfüllt. Darüber hinaus wird eine nicht abschliessende Liste an Massnahmen für eine erweiterte Kompatibilität empfohlen.

**Tabelle: Gegenüberstellung der minimalen und erweiterten Anforderungen an digitale Schnittstellen**

| Thema | Mindestanforderungen | Erweiterte Kompatibilität |
| --- | --- | --- |
| Datenumfang | Import und Export sämtlicher Datenfelder des Kerndatensatzes des Swiss Inv zu Re-Use-Bauteilen | Unterstützung weiterer standardisierter Datenfelder aus dem [Datenfeldverzeichnis](../dictionary/DE.md) des Swiss Inv |
| Datenstruktur | Import und Export müssen mindestens in Form einer flachen Tabelle im CSV-Format gemäss RFC 4180 möglich sein (Komma als Trennzeichen), welches deutsche und französische Umlaute unterstützt (z. B. UTF-8-Kodierung); Felder, die Kommas, Anführungszeichen oder Zeilenumbrüche enthalten, werden in doppelte Anführungszeichen gesetzt; die erste Zeile enthält die eindeutigen Titel der Datenfelder (Keys); der Umfang der exportierten Datenfelder des Kerndatensatzes darf bis auf die Identifikation des Bauteilpasses (Bauteil-ID oder Bezeichnung) gekürzt exportiert werden; die Reihenfolge der Spalten darf beliebig sein; jede weitere Zeile entspricht je einem Bauteilpass | Für einen durchgängigen Datenfluss kann eine Datenschnittstelle direkt zu Excel oder IFC sinnvoll sein; um eine systemübergreifende eindeutige Identifikation zu gewährleisten, wird die Vergabe einer UUID zu jedem Bauteilpass empfohlen; Datenfelder zu Gebäuden oder Kontakten können pro Bauteilpass hinterlegt werden |
| Sprache | Die im Datenfeldverzeichnis definierten Keys müssen beim Import und Export unterstützt werden; eine Unterstützung der sprachlichen Übersetzungen ist nicht erforderlich | Die deutschen und französischen Übersetzungen der Datenfelder und Werte der Auswahllisten können beim Import und Export gelesen und geschrieben werden; damit wird neben der maschinellen Verarbeitung auch die menschliche Lesbarkeit der ausgetauschten Daten verbessert |
| Freie Datenfelder | Nicht Bestandteil der Mindestanforderungen | Es können zusätzliche, nicht standardisierte Datenfelder ergänzt werden; sie sollen möglichst den Namenskonventionen für Keys folgen; um Datenverluste zu vermeiden, wenn eine erweiterte Datenstruktur auf den Kerndatensatz reduziert wird, kann ein Mapping der Informationen aus weiteren Datenfeldern in geeignete Datenfelder des Kerndatensatzes unterstützt werden; zum Beispiel können Informationen aus den Datenfeldern «Farbe» oder «Gewicht» in das Feld «Weitere Informationen» zusammengeführt werden |

# Datenfeldverzeichnis

## Zweck und Umfang

Das Datenfeldverzeichnis definiert die in Swiss Inv harmonisierten Datenfelder zur Beschreibung von Re-Use-Bauteilen in Bauteilpässen. Es legt für jedes Datenfeld einen eindeutigen technischen Schlüssel (Key), eine deutsche und französische Übersetzung, eine Definition sowie das Format und gegebenenfalls zulässige Auswahllisten fest.

Das Datenfeldverzeichnis bildet die Grundlage für eine einheitliche Erfassung und den standardisierten Austausch von Informationen zwischen unterschiedlichen Akteurinnen und digitalen Anwendungen.

Es umfasst Datenfelder zu Bauteilen sowie zu weiteren Bezugsobjekten, beispielsweise Quellobjekte oder Projektbeteiligte. Das Datenfeldverzeichnis umfasst einen Kerndatensatz und weitere Datenfelder. Der Kerndatensatz soll in der Weiterentwicklung des Swiss Inv möglichst konstant bleiben, während weitere Datenfelder gegebenenfalls kleinschrittiger überarbeitet und erweitert werden.

Die im Datenfeldverzeichnis aufgeführten Datenfelder und Definitionen dienen der Harmonisierung. Sie legen nicht in jedem Fall fest, wann oder durch wen eine Information im Verlauf des Wiederverwendungsprozesses erhoben werden muss. Die Verbindlichkeit und der Anwendungsbereich der einzelnen Datenfelder ergeben sich aus den jeweiligen Anforderungen und Anwendungsprofilen von Swiss Inv.

Das vollständige [Datenfeldverzeichnis](../dictionary/DE.md) mit allen Datenfeldern und Auswahllisten wird aus den Daten dieses Repositorys erzeugt. Datenfelder des Kerndatensatzes sind dort als «Kern» ausgewiesen, weitere Datenfelder als «Erweiterung».

## Formattypen

Die Formattypen, welche im Datenfeldverzeichnis angegeben werden, sind im Abschnitt [Formate](../dictionary/DE.md#formate) des Datenfeldverzeichnisses erläutert.

## Namenskonventionen für Keys

Die Struktur des Datenfeldverzeichnisses folgt Regeln, welche für die spätere Erweiterung der Datenfelder sowie die freie Ergänzung nicht standardisierter Attribute übernommen werden sollten.

- Jedes Datenfeld und jeder Wert einer Auswahlliste ist über einen eindeutigen Key identifiziert. Der Key ist in Englisch und im Camel Case formatiert.
- Für jedes Datenfeld gibt es eine deutsche und französische Übersetzung. Übersetzungen beginnen mit einem Grossbuchstaben. Ausnahmen bilden Eigennamen wie «eBKP-H», Einheiten wie «m²» und dergleichen.
- Der Key eines Datenfelds, welches zusätzliche Informationen oder Erläuterungen zu einem anderen Datenfeld ergänzt und mehrzeiligen Freitext erlaubt, wird aus dem Key des betroffenen Datenfelds und dem Suffix «Notes» gebildet.
- Die Zuweisung eines Datenfelds zu einer Entität ist durch ein Präfix ausgewiesen. Wenn kein Präfix angegeben ist, bezieht sich das Datenfeld auf das Bauteil.

Beispiele:

| Datenfeld | Key |
| --- | --- |
| Materialkategorie | `material` |
| Zusatzinformation Material | `materialNotes` |
| Name des Bauteils | `name` |
| Name des Projekts | `projectName` |
| Name der Eigentümerin des Projekts | `projectOwnerName` |
| Name der Eigentümerin des Zielobjekts | `receivingBuildingOwnerName` |

Unvollständige Liste möglicher Präfixe:

| Entität | Präfix |
| --- | --- |
| Projekt | `project` |
| Quellobjekt | `donorBuilding` |
| Zielobjekt | `receivingBuilding` |
| Lager | `location` |
| Eigentümerin | `owner` |
| Planerin | `planner` |
| Auftraggeberin Wiederverwendungs-Audit | `projectAuditClient` |
| Auftragnehmerin Wiederverwendungs-Audit | `projectAuditor` |
| Masterposition eines Bauteils | `parent` |
