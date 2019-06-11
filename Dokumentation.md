# 1. Einleitung
## Änderungshistorie
* Erstellung Wiki 11.6.2019

## Abkürzungs- und Begriffsverzeichnis
DHBW = Duale Hochschule Baden-Württemberg

## Inhalt des Dokuments
Dieses Dokument beinhaltet eine ausführliche technische Dokumentation der Umsetzung der gestellten Anforderungen sowie ein Benutzerhandbuch, welches die Verwendung des Systems für Vorlesungsplanende und Kalendernutzende detailliert erläutert.

## Zweck/Motivation

## Zielgruppe/Leserkreis
Die Zielgruppe dieser Dokumentation sind alle Personen, die am Prozess der Vorlesungsplanung der DHBW Stuttgart Fakultät Wirtschaft beteiligt sind.

## Referenzierte Dokumente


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
![Prozessverlauf](C:\Users\dettlinc\OneDrive - Hewlett Packard Enterprise\Documents\dhbw\6. Semester\Projekt)
# 2. Darstellung der Architektur/IT-Infrastruktur (Bestandsdokument)
(bzgl. Softkomponenten, Datenbanksystem, Jobs, Dienstprogramme etc.,)

## Allgemeine Einschränkungen

## Softwarearchitektur

## Systemvoraussetzungen

# 3. Festlegungen für die Softwareentwicklung
## Quellcode- und Namenskonventionen
## Paketstruktur
## Versionierung, Releases und Versionsverwaltung
## Kommentare/Kommentierung

# 4. Installation (und Starten) der Software
## Installation
Bei Erfüllung aller Systemvoraussetzungen kann das System durch folgende Schritte installiert werden.
1. 

# 5. Betrieb
## Bedienung der Software


## Verfügbarkeitszeiten
## Aufnahme und Unterbrechung des Betriebs
## Laufender Betrieb
## Test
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

