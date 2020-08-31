# User guide
The following user guide describes how to use the Hyrise Cockpit.  
Die folgende Anleitung beschreibt wichtige Prozesse in der Bedienung des Hyrise-Cockpits.
## Contents
### Databasesettings
* [Add a database](#Add-a-database)
* [Delete a database](#delete-a-database)
* [Send an SQL query](#send-an-sql-query)
### Plugins
* [Activate and deactivate plugins](#activate-and-deactivat-plugins)
* [Chanage settings of a plugin](#change-settings-of-a-plugin)
* [Get the plugin-Logs inside of the plugins overview](#get-the-Plugin-Logs-inside-of-the-plugins-overview)
* [Get the plugin-Logs inside of the diagrams](#get-the-Plugin-Logs-inside-of-the-diagrams)
### Workload settings
* [Loading and unloading of data into the database](#loading-an-unloading-of-data-into-the-database)
* [Start a workload](#Start-a-workload)
* [End a workload](#end-a-workload)
* [Change a running workload](#Change-a-running-workload)
### Settings of the monitoring entities 
* [Edit the displayed metrics](#Edit-the-displayed-metrics)
* [Edit the displayed databases](#Edit-the-displayed-databases)
* [Setting the continuous time and update intervals](#Setting-the-continuous-time-and-update-intervals)
* [Setting static time periods](#Setting-static-time-periods)


## Add a database
* Press the field to display the database list:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Press the button to add a database:
![Datenbank hinzufügen](https://user-images.githubusercontent.com/38442947/88585794-cc7f9e00-d053-11ea-8cf7-5e2748fe273c.png)
* Enter the data. The database id is used directly by the host. You can still manually change it to your preference. How exactly the host must be specified is determined by the network configuration. For example, if a Hyrise instance is running on the machine `123.123.123.123` on port `1234`, you would need to add `123.123.123.123` in the host field and `1234` in the port field. If you added the host and port you can also select the number of workers. A worker is a process that sends the queries from a workload to the hyrise. More workers mean more pressure on the hyrise. But be aware that workers cost system resources and sometimes just a few workers are enough. After you selected the number of workers click on the 'Save' button:
![Datenbank Dialog](https://user-images.githubusercontent.com/38442947/88586168-56c80200-d054-11ea-94ad-f96282c293fd.png)

## Delete a database
* Press the field to display the database list:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Click the delete symbol:
![Datenbank Ansicht](https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png)
* Click the 'Remove' button:
![Remove Dialog](https://user-images.githubusercontent.com/38442947/88587329-149fc000-d056-11ea-8d1f-eae9c59af873.png)

## Send an SQL query
* Press the field to display the database list:
![Feld für Datenbanken](https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png)
* Click the Sql-Button:
![Datenbank Ansicht](https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png)
* Enter the SQL query and click "send query" to send it to the database:
![SQl-Dialog](https://user-images.githubusercontent.com/38442947/88587898-fd150700-d056-11ea-95a7-9f6c58dc5e98.png)
* After the SQL query is processed you can see the results of it:
![SQL-Ergebnis](https://user-images.githubusercontent.com/38442947/88588184-6eed5080-d057-11ea-9bc6-3b3522992674.png)

## Activate and deactivate plugins
* Press the field to display the plugin overview:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* Activate or deactivate the desired plugin by pressing the switch (The plugin window can be moved freely):
![Plugin Dialog](https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png)

## Chanage settings of a plugin](#change-settings-of-a-plugin
* Press the field to display the plugin overview:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* By pressing the gearwheel when the plugin is activated, all possible settings are displayed:
![Plugin Ansicht](https://user-images.githubusercontent.com/38442947/88626395-d97bac00-d0aa-11ea-9170-d1a9bc2cd57a.png)
* You can change the plugin settings and click 'Save'. Moreover, you can get an explanation for all the settings by hovering over the 'question mark':
![Plugin Einstellungen Ansicht](https://user-images.githubusercontent.com/38442947/88626555-1d6eb100-d0ab-11ea-8e2f-609fbfd64b41.png)

## Get the plugin-Logs inside of the plugins overview
* Press the field to display the plugin overview:
![Feld für Pluginübersicht](https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png)
* By pressing on 'plugin log messages' the display can be expanded:
![Plugin Dialog](https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png)
* The text field of the logs updates itself and can be scrolled:
![Plugin Log Nachrichten](https://user-images.githubusercontent.com/38442947/88633274-0c2aa200-d0b5-11ea-9fb6-f535599cb312.png)

## Get the plugin-Logs inside of the diagrams
* Log messages are drawn as gray bars in the line graphs at the time they occur:
![Diagramm](https://user-images.githubusercontent.com/38442947/88633654-9410ac00-d0b5-11ea-816a-2a8149a484ff.png)
* If you click on these lines you get the log message displayed. (You can move these log messages freely and can close them by pressing 'x'): 
![Plugin Popup](https://user-images.githubusercontent.com/38442947/88633921-f5387f80-d0b5-11ea-8c8e-11d436652a10.png)

## Loading and unloading of data into the database
* Click the field for the workload settings:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* Select in the workload setting the data you want to load. The data consists of the binary tables for the selected workload/benchmark:
![Daten laden](https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png)

## Start a workload
* Click the field for the workload settings:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* First you need to load the data (binary tables) for the workload you want to run. If you want to run a mix of workloads (for example TPC-H and TPC-DS) you need to load for every workload the data. Otherwise, no binary tables are loaded and a start is not possible:
![Daten laden](https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png)
* Select the workload (or workloads) and define the number of requests per second that should be sent to every database. For that, you can enter a number or change the slider. Subsequently, click on 'Play': 
![Workload Dialog](https://user-images.githubusercontent.com/38442947/88636138-cf60aa00-d0b8-11ea-8173-d5a9dd702731.png)
* If a workload is running the 'Play'-Button is green:
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)

## End a workload
* Click the field for the workload settings:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* If the 'Play'-Button is green (so a workload is running) you can press stop (Delete al queries in the waiting queue):
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)

## Change a running workload
* Click the field for the workload settings:
![Feld für Workloadeinstellungen](https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png)
* The SQL-Queries which are sent to the database per second can be changed by using the slider or text input. :
![Workload läuft Dialog](https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png)
* When the workload is activated, the detailed settings can be called up by switching tabs:
![Workload tabs](https://user-images.githubusercontent.com/38442947/88637436-709c3000-d0ba-11ea-8907-4b0efe6742a3.png)
* In the detailed settings, a weight can be set for each request in the workload using the slider or text input: 
![Workload Detaileinstellungen](https://user-images.githubusercontent.com/38442947/88636750-9d9c1300-d0b9-11ea-97c5-22a2c9f71b58.png)
**Be aware, if you started your workload with a high frequency it is possible that the queue with all the queries that the worker uses to send the request to the database is very large. The new distribution of the queries defined by the new workload setting will take action until all queries from the time before the change of the settings are processed by the worker. All queries a process in LIFO. If you want to let the new distribution take immediate effect you need to restart the workload.**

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









