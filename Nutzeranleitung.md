# Nutzeranleitung
Die folgende Anleitung beschreibt wichtige Prozesse in der Bedienung des Hyrise-Cockpits.
## Inhaltsverzeichnis
### Datenbankeinstellungen
* [Hinzufügen einer Datenbank](#Hinzufügen-einer-Datenbank)
* [Löschen einer Datenbank](#Löschen-einer-Datenbank)
* [SQL-Anfrage senden](#SQL-Anfrage-senden)
### Plugins
* [Plugins aktivieren und deaktivieren](#Plugins-aktivieren-und-deaktivieren)
* [Einstellung eines Plugins ändern](#Einstellung-eines-Plugins-ändern)
* [Abrufen der Plugin-Logs in der Pluginübersicht](#Abrufen-der-Plugin-Logs-in-der-Pluginübersicht)
* [Abrufen der Plugin-Logs in den Diagrammen](#Abrufen-der-Plugin-Logs-in-den-Diagrammen)
### Workload Bedienung
* [Laden und Entfernen von Daten in die Datenbanken](#Laden-und-Entfernen-von-Daten-in-die-Datenbanken)
* [Workload starten](#Workload-starten)
* [Workload beenden](#Workload-beenden)
* [Laufenden Workload bearbeiten](#Laufenden-Workload-bearbeiten)
### Einstellung Monitoringseiten
* [Bearbeiten der angezeigten Metriken](#Bearbeiten-der-angezeigten-Metriken)
* [Bearbeiten der angezeigten Datenbanken](#Bearbeiten-der-angezeigten-Datenbanken)
* [Einstellen der kontinuierlichen Zeit- und Aktualisierungsintervalle](#Einstellen-der-kontinuierlichen-Zeit-und-Aktualisierungsintervalle)
* [Einstellen von statischen Zeiträumen](#Einstellen-von-statischen-Zeiträumen)


## Hinzufügen einer Datenbank
* Feld zum Anzeigen der Datenbankliste drücken:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Knopf zum Hinzufügen einer Datenbank drücken:
![Datenbank hinzufügen](https://user-images.githubusercontent.com/38442947/88585794-cc7f9e00-d053-11ea-8cf7-5e2748fe273c.png)
* Daten eingeben. Die DatenbankId wird dabei direkt vom Host übernommen, kann aber auch individuell angepasst werden. Wie genau der Host angegeben werden muss, wird durch die Netzwerkkonfiguration festgelegt. Zuletzt auf 'Save' drücken:
![Datenbank Dialog](https://user-images.githubusercontent.com/38442947/88586168-56c80200-d054-11ea-94ad-f96282c293fd.png)

## Löschen einer Datenbank
* Feld zum Anzeigen der Datenbankliste drücken:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Löschen-Symbol drücken:
![Datenbank Ansicht](https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png)
* Durch 'Remove' bestätigen:
![Remove Dialog](https://user-images.githubusercontent.com/38442947/88587329-149fc000-d056-11ea-8d1f-eae9c59af873.png)

## SQL-Anfrage senden
* Feld zum Anzeigen der Datenbankliste drücken:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Sql-Button drücken:
![Datenbank Ansicht](https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png)
* SQL-Anfrage eingeben und mit "send query" an die Datenbank senden:
![SQl-Dialog](https://user-images.githubusercontent.com/38442947/88587898-fd150700-d056-11ea-95a7-9f6c58dc5e98.png)
* Das Ergebnis kann anschließend eingesehen werden:
![SQL-Ergebnis](https://user-images.githubusercontent.com/38442947/88588184-6eed5080-d057-11ea-9bc6-3b3522992674.png)

## Plugins aktivieren und deaktivieren
* Feld zum Anzeigen der Pluginübersicht drücken:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* Gewünschtes Plugin durch drücken auf den Schalter aktivieren deaktivieren (das Plugin Fenster kann frei bewegt werden):
![Plugin Dialog](https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png)

## Einstellung eines Plugins ändern
* Feld zum Anzeigen der Pluginübersicht drücken:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* Durch drücken auf das Zahnrad bei einem aktivierten Plugin werde alle möglichen Einstellungen angezeigt:
![Plugin Ansicht](https://user-images.githubusercontent.com/38442947/88626395-d97bac00-d0aa-11ea-9170-d1a9bc2cd57a.png)
* Die Plugin Einstellungen können durch Eingabe und Senden mithilfe von 'Save' geändert werden. Zusätzlich kann durch Hovern über das 'Fragezeichenfeld' eine Erklärung der Einstellung dargestellt werden:
![Plugin Einstellungen Ansicht](https://user-images.githubusercontent.com/38442947/88626555-1d6eb100-d0ab-11ea-8e2f-609fbfd64b41.png)

## Abrufen der Plugin-Logs in der Pluginübersicht
* Feld zum Anzeigen der Pluginübersicht drücken:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* Durch drücken auf 'plugin log messages' kann die Anzeige erweitert werden:
![Plugin Dialog](https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png)
* Das Textfeld für die Logs aktualisiert sich selbständig und ist scrollbar:
![Plugin Log Nachrichten](https://user-images.githubusercontent.com/38442947/88633274-0c2aa200-d0b5-11ea-9fb6-f535599cb312.png)

## Abrufen der Plugin Logs in den Diagrammen
* Lognachrichten werden als graue Balken zum Zeitpunkt ihres Auftretens in die Liniendiagramme gezeichnet:
![Diagramm](https://user-images.githubusercontent.com/38442947/88633654-9410ac00-d0b5-11ea-816a-2a8149a484ff.png)
* Diese Linien können angeklickt werden, was die jeweilige Lognachricht anzeigt(diese sind frei beweglich und können durch das 'x' geschlossen werden): 
![Plugin Popup](https://user-images.githubusercontent.com/38442947/88633921-f5387f80-d0b5-11ea-8c8e-11d436652a10.png)

## Laden und Entfernen von Daten in die Datenbanken
* Feld für die Workloadeinstellungen drücken:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* In den Workloadeinstellungen die gewünschten Daten wählen oder abwählen(TCP-H 0.1 ist per default vorgeladen):
![Daten laden](https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png)

## Workload starten
* Feld für die Workloadeinstellungen drücken:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* Daten für den jeweiligen Workload laden, da sonst das Starten des Workloads nicht möglich ist:
![Daten laden](https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png)
* Workload auswählen und die jeweilige Anzahl von Anfragen pro Sekunde, die an die Datenbank gesendet werden, wählen(Eingabe per Zahl oder Schieberegler). Anschließend auf 'Play' drücken: 
![Workload Dialog](https://user-images.githubusercontent.com/38442947/88636138-cf60aa00-d0b8-11ea-8173-d5a9dd702731.png)
* Bei laufenden Workload färbt sich der 'Play'-Knopf grün:
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)

## Workload beenden
* Feld für die Workloadeinstellungen drücken:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* Bei laufenden Workload ist der 'Play'-Knopf grün gefärbt, jetzt kann Stopp gedrückt werden (löscht alle anfragen in der Warteschlange):
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)

## Laufenden Workload bearbeiten
* Feld für die Workloadeinstellungen drücken:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* Die Anfragen, welche pro Sekunde an die Datenbank gesendet werden, können durch den Schieberegler oder die Texteingabe bearbeitet werden:
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)
* Bei aktiviertem Workload können durch einen Tabwechsel die Detaileinstellungen aufgerufen werden:
![Workload tabs](https://user-images.githubusercontent.com/38442947/88637436-709c3000-d0ba-11ea-8907-4b0efe6742a3.png)
* In den Detaileinstellungen kann durch den Schieberegler oder die Texteingabe für jede Anfrage im Workload ein Geweicht festgelegt werden: 
![Workload Detaileinstellungen](https://user-images.githubusercontent.com/38442947/88636750-9d9c1300-d0b9-11ea-97c5-22a2c9f71b58.png)

## Bearbeiten der angezeigten Metriken
* Je nachdem welche Monitoringseite (Overview, Comparison und Workload Analysis) gerade geöffnet ist, kann diese durch drücken auf das Zahnrad bearbeitet werden:
![Monitoringseiten](https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png)
* Für die jeweilige Seite können hier die Metriken durch drücken auf das 'Auge' an- und abgewählt werden:
![Workload Metriken](https://user-images.githubusercontent.com/38442947/88639232-d5588a00-d0bc-11ea-85f3-e34de0f7af45.png)

## Bearbeiten der angezeigten Datenbanken
* Je nachdem welche Monitoringseite (Overview, Comparison und Workload Analysis) gerade geöffnet ist, kann diese durch drücken auf das Zahnrad bearbeitet werden:
![Monitoringseiten](https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png)
* Für die jeweilige Seite können hier die Datenbanken durch drücken auf das 'Auge' an- und abgewählt werden:
![Workload Metriken](https://user-images.githubusercontent.com/38442947/88639232-d5588a00-d0bc-11ea-85f3-e34de0f7af45.png)

## Einstellen der kontinuierlichen Zeit und Aktualisierungsintervalle
* Je nachdem welche Monitoringseite (Overview, Comparison und Workload Analysis) gerade geöffnet ist, kann diese durch drücken auf das Zahnrad bearbeitet werden:
![Monitoringseiten](https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png)
* Hier den Reiter 'Time Range' auswählen:
![Zeit Reiter](https://user-images.githubusercontent.com/38442947/88639734-63cd0b80-d0bd-11ea-965a-48d268c903e1.png)
* Der beobachtete Zeitraum kann durch das 'Observed Time Range'-Dropdown auf den gewünschten Wert gesetzt werden:
![image](https://user-images.githubusercontent.com/38442947/88640290-10a78880-d0be-11ea-83c9-b11b42310549.png)
* Das Aktualisierungsintervall kann durch das 'Aggregation Interval'-Dropdown gesetzt werden (die möglichen Intervalle unterscheiden sich je nach beobachteten Zeitraum):
![Aktualisierungsintervall](https://user-images.githubusercontent.com/38442947/88640426-40569080-d0be-11ea-8187-e82e871e07ff.png)
* Wenn aktuell eine statische Abfrage ausgeführt wird, dann muss 'SET CONTINUOUS TIME RANGE' gedrückt werden(sonst geschieht die Aktualisierung automatisch):
![image](https://user-images.githubusercontent.com/38442947/88643062-86612380-d0c1-11ea-9fbf-52a958bac87d.png)
* Der grüne Punkt hinter 'Continuous Range' zeigt, ob aktuell eine kontinuierliche Abfrage der Datenbankdaten geschieht (Kontinuierlich bedeutet, dass die Daten in regelmäßigen Abständen aktualisiert werden): 
![laufende kontinuierliche Abfrage](https://user-images.githubusercontent.com/38442947/88639923-9d9e1200-d0bd-11ea-97e5-df7e2206414c.png)

## Einstellen von statischen Zeiträumen
* Je nachdem welche Monitoringseite (Overview, Comparison und Workload Analysis) gerade geöffnet ist, kann diese durch drücken auf das Zahnrad bearbeitet werden:
![Monitoringseiten](https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png)
* Hier den Reiter 'Time Range' auswählen:
![Zeit Reiter](https://user-images.githubusercontent.com/38442947/88639734-63cd0b80-d0bd-11ea-965a-48d268c903e1.png)
* Unten zur Seite zur Bearbeitung von statischen Zeiträumen wechseln:
![satischer Reiter](https://user-images.githubusercontent.com/38442947/88641035-f3bf8500-d0be-11ea-8d10-24ad5606958d.png)
* Start- und Enddatum mit jeweiligen Zeitpunkt angeben(diese müssen in der Vergangenheit liegen):
![Zeit auswählen](https://user-images.githubusercontent.com/38442947/88641446-83fdca00-d0bf-11ea-9ac5-da92d5abaabe.png)
* Intervall für die Aggregation der Punkte angeben:
![statisches Aktualisierungsintervall](https://user-images.githubusercontent.com/38442947/88641702-db9c3580-d0bf-11ea-959b-9086d5e7902a.png)
* 'SET STATIC TIME RANGE' drücken:
![statisches Intervall senden](https://user-images.githubusercontent.com/38442947/88642648-09ce4500-d0c1-11ea-9e98-160073c11776.png)
* Der grüne Punkt hinter 'Static Range' zeigt, dass aktuell statische Diagramme angezeigt werden(statische Diagramme aktualisieren sich nicht automatisch)
![laufende statische Abfrage](https://user-images.githubusercontent.com/38442947/88642897-53b72b00-d0c1-11ea-884d-c320c8bb8349.png)









