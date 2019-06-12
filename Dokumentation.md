# 1. Einleitung
## Änderungshistorie
* Erstellung Wiki 11.6.2019

## Abkürzungs- und Begriffsverzeichnis
DHBW = Duale Hochschule Baden-Württemberg

## Inhalt des Dokuments
Dieses Dokument beinhaltet eine ausführliche technische Dokumentation der Umsetzung der gestellten Anforderungen sowie ein Benutzerhandbuch, welches die Verwendung des Systems für Vorlesungsplanende und Kalendernutzende (Studierende, Dozierende, Studiengangsleitung, Sekretariate) detailliert erläutert.
Weitere Details zur Konzeption und zu Anforderungen an das System sind in dem Paper "Prozessunterstützung der Vorlesungsplanung einer dualen Hochschule" zu finden.

## Zweck/Motivation
Motivation dieses Projekts ist die Verbesserung und Vereinfachung des Vorlesungsplanungsprozesses der Fakultät Wirtschaft an der DHBW. Dies soll durch Verminderung von Medienbrüchen und der Verwendung einer Online-Plattform mit Kalenderfunktionen, die an der Hochschule bereits etabliert ist, erreicht werden.

## Zielgruppe/Leserkreis
Die Zielgruppe dieser Dokumentation sind alle Personen, die am Prozess der Vorlesungsplanung der DHBW Stuttgart Fakultät Wirtschaft beteiligt sind.

## Referenzierte Dokumente
* Paper "Prozessunterstützung der Vorlesungsplanung einer dualen Hochschule"

## Gesetzliche Regelungen
Datenschutzrichtlinien werden eingehalten, indem keine personenbezogenen Daten mit durch das System bereitgestellt werden. Nutzer werden initial an anderer Stelle angelegt und in diesem System nicht dargelegt.

## Leistungsbeschreibung 
(Darstellung der Geschäftsprozesse, die durch den Softwarebetrieb unterstützt werden)
Neuer Prozess der Vorlesungsplanung nach Einführung des Systems:

Step 1: Frau Hentze legt Kurs an

Step 2: SGL trägt Brückentage, Gesundheitstage o.Ä., Vorlesungszeitraum und Klausurenphase ein

Step 2b: SGL fügt Klausur und Vorlesungsinformationen ein

Step 3: SGL fügt Dozent1 zum Kurs hinzu (schreibend)

Step 4: Dozent trägt Termine ein

Step 5: SGL setzt Dozent auf lesend (Studentenrolle)

Step 6: SGL passt ggf. Namenskonventionen an und exportiert aktuellen ics Stand

Step 7: SGL fügt Dozent 2 zum Kurs hinzu (schreibend)

Step 8: Dozent trägt Termine ein

Step 9: SGL setzt Dozent auf lesend

Step 10: passt ggf. Namenskonventionen an und exportiert aktuellen ics Stand

Step 11: SGL fügt Dozent 3 hinzu etc.

Step 11+x: SGL fügt Studenten zu dem Kurs hinzu (lesend) ODER SGL schickt Kalender export link per Mail dann können Studenten das in ihre Kalender einbinden

![Grafik Prozess](https://github.com/cdett/Vorlesungsplanung/blob/master/pozess.png?raw=true)

# 2. Darstellung der Architektur/IT-Infrastruktur (Bestandsdokument)
(bzgl. Softkomponenten, Datenbanksystem, Jobs, Dienstprogramme etc.,)

![Grafik Moodle Aufbau](https://github.com/cdett/Vorlesungsplanung/blob/master/Moodleaufbau.png?raw=true)

## Allgemeine Einschränkungen


## Softwarearchitektur


## Systemvoraussetzungen
* Moodle Version 3.1

# 3. Festlegungen für die Softwareentwicklung
## Quellcode- und Namenskonventionen
## Paketstruktur
## Versionierung, Releases und Versionsverwaltung
## Kommentare/Kommentierung

# 4. Installation (und Starten) der Software
## Installation
Bei Erfüllung aller Systemvoraussetzungen kann das System durch folgende Schritte installiert werden.
1. Schritt eins

# 5. Betrieb
## Bedienung der Software


## Verfügbarkeitszeiten
## Aufnahme und Unterbrechung des Betriebs
## Laufender Betrieb
## Test
* Testumgebung: 
## Benutzerdokumentation 
(Arbeitsanweisungen, nach Fachgebiet des Sachbearbeiters strukturiert)
## Informationen zur grundlegenden Funktionsweise der Software
## Customizing Dokumentation
(systemische und fachliche Voreinstellungen und default-Belegungen von Datenfeldern)

# 6. Sicherheitshinweise

# 7. Disastermanagement
## Fehlersuche und Fehlerbehebung, Ratschläge zur Problembehandlung

# 8. Hinweis auf weiterführende Informationsquellen und Literaturtipps
## Schulungsunterlagen

# 9. Ausblick auf nachfolgende Forschung und Entwicklung am Projekt
* Termine verschiedener Kurse verschiedenfarblich hervorheben
* Klausur farblich hervorheben
* Uhrzeiten formatierbar (fettgedruckt wenn nicht Standard)
* Anzeige Uhrzeiten der Termine in Monatsübersichten
* Export von nur auf einem Kurs bezogene Termine
* Dozenten nur eigene Termine bearbeiten können

## Noch nicht umgesetzte Anforderungen
**Soll-Kriterien:**
1. Der Administrator sollte fähig sein, Vorlesungsbezeichnungen mit den zugehörigen Dozenten im System hinterlegen zu können
_2. Das System sollte fähig sein, im Kalender Feiertage anzuzeigen-> Kalender Abonnement,feiertage online ics file(Gesunheitstage etc). Diese wird abonniert, so müssen die Termine nicht einzeln eingetragen werden_
3. Das System sollte fähig sein, die Anzahl und die Bezeichnung der Vorlesungsfächer, die Anzahl der Stunden je Vorlesungsfach, die jeweiligen Dozenten je Vorlesungsfach und die Klausuren (Name, Fächer, Dauer) vom letzten Jahr dem Administrator anzuzeigen 
4. Der Studierende sollte fähig sein,  alle Termine seines Kurses in einer Ansicht zu sehen
5. Der Dozent sollte fähig sein, alle Termine aller seiner Kurse in einer Ansicht zu sehen
6. Der Administrator sollte fähig sein, pro Kurs alle Termine dieses Kurses in einer Ansicht zu sehen
_7. Das System sollte fähig sein, im Kalender innerhalb eines Kurses mehrere Vorlesungen zur gleichen Zeit anzuzeigen_
8. Das System sollte dem Administrator die Möglichkeit bieten, einen Warnhinweis zu erhalten, wenn mehrere Vorlesungen zur gleichen Zeit in einem Kurs eingetragen sind
9. Das System sollte dem Administrator und dem Dozent die Möglichkeit bieten, einen Warnhinweis zu erhalten, wenn Abweichungen von der vorgegebenen Stundenzahl je Kurs und je Vorlesungsfach vorliegen
10. Das System sollte fähig sein, die Anzahl bzw. die Dauer eingetragener Termine pro Vorlesungsfach mit der vorgegebenen Anzahl Stunden pro Vorlesungsfach abzugleichen

**Kann-Kriterien:**
1. Der Administrator kann fähig sein, einzustellen, ob und wann das System an den Planungsbeginn erinnert
2. Der Administrator kann fähig sein, für jeden Prozessschritt editierbare E-Mail Vorlagen (Standardtexte) spezifisch für einzelne Dozenten zu hinterlegen
3. Der Administrator kann fähig sein, Termine zu formatieren
4. Der Administrator kann fähig sein, eine Klausurenphase im Kalender einzustellen
5. Das System kann fähig sein, über Moodle verschickte E-Mails vom Vorjahr anzuzeigen
6. Das System kann fähig sein, die Klausurenphase visuell im Kalender  zu kennzeichnen
7. Das System kann dem Administrator die Möglichkeit bieten, nach Ende der Planungsphase einen Hinweis für die Benachrichtigung an den Kurs und Dozenten anzuzeigen
8. Das System kann fähig sein, den Kalender als PDF mit Zeilenübersicht der Wochen zu exportieren
9. Das System kann fähig sein, an den Planungsbeginn zu erinnern
10. Das System kann fähig sein, über Moodle verschickte E-Mails vom Vorjahr zu speichern 