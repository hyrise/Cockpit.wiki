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
<img src="https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png" height="96" width="192">

* Press the button to add a database:
<img src="https://user-images.githubusercontent.com/38442947/88585794-cc7f9e00-d053-11ea-8cf7-5e2748fe273c.png" height="48" width="96">

* Enter the data. The database id is used directly by the host. You can still manually change it to your preference. How exactly the host must be specified is determined by the network configuration. For example, if a Hyrise instance is running on the machine `123.123.123.123` on port `1234`, you would need to add `123.123.123.123` in the host field and `1234` in the port field. If you added the host and port you can also select the number of workers. A worker is a process that sends the queries from a workload to the hyrise. More workers mean more pressure on the hyrise. But be aware that workers cost system resources and sometimes just a few workers are enough. After you selected the number of workers click on the 'Save' button:
<img src="https://user-images.githubusercontent.com/38442947/88586168-56c80200-d054-11ea-94ad-f96282c293fd.png" height="200" width="400">

## Delete a database
* Press the field to display the database list:
<img src="https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png" height="96" width="192">

* Click the delete symbol:
<img src="https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png" height="48" width="250">

* Click the 'Remove' button:
<img src="https://user-images.githubusercontent.com/38442947/88587329-149fc000-d056-11ea-8d1f-eae9c59af873.png" height="200" width="400">

## Send an SQL query
* Press the field to display the database list:
<img src="https://user-images.githubusercontent.com/38442947/88585559-83c7e500-d053-11ea-838a-f0a00983277c.png" height="96" width="192">

* Click the Sql-Button:
<img src="https://user-images.githubusercontent.com/38442947/88587197-db675000-d055-11ea-90af-ffcd54c3cbe8.png" height="48" width="250">

* Enter the SQL query and click "send query" to send it to the database:
<img src="https://user-images.githubusercontent.com/38442947/88587898-fd150700-d056-11ea-95a7-9f6c58dc5e98.png" height="200" width="500">

* After the SQL query is processed you can see the results of it:
<img src="https://user-images.githubusercontent.com/38442947/88588184-6eed5080-d057-11ea-9bc6-3b3522992674.png" height="100" width="400">

## Activate and deactivate plugins
* Press the field to display the plugin overview:
<img src="https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png" height="96" width="192">

* Activate or deactivate the desired plugin by pressing the switch (The plugin window can be moved freely):
<img src="https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png" height="300" width="500">

## Chanage settings of a plugin](#change-settings-of-a-plugin
* Press the field to display the plugin overview:
<img src="https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png" height="96" width="192">

* By pressing the gearwheel when the plugin is activated, all possible settings are displayed:
<img src="https://user-images.githubusercontent.com/38442947/88626395-d97bac00-d0aa-11ea-9170-d1a9bc2cd57a.png" height="46" width="500">

* You can change the plugin settings and click 'Save'. Moreover, you can get an explanation for all the settings by hovering over the 'question mark':
<img src="https://user-images.githubusercontent.com/38442947/88626555-1d6eb100-d0ab-11ea-8e2f-609fbfd64b41.png" height="46" width="500">

## Get the plugin-Logs inside of the plugins overview
* Press the field to display the plugin overview:
<img src="https://user-images.githubusercontent.com/38442947/88625923-fc599080-d0a9-11ea-9f25-b35eb548bbfb.png" height="96" width="192">

* By pressing on 'plugin log messages' the display can be expanded:
<img src="https://user-images.githubusercontent.com/38442947/88626111-58241980-d0aa-11ea-8f9a-463c6aa421e0.png" height="300" width="500">

* The text field of the logs updates itself and can be scrolled:
<img src="https://user-images.githubusercontent.com/38442947/88633274-0c2aa200-d0b5-11ea-9fb6-f535599cb312.png" height="400" width="450">

## Get the plugin-Logs inside of the diagrams
* Log messages are drawn as gray bars in the line graphs at the time they occur:
<img src="https://user-images.githubusercontent.com/38442947/88633654-9410ac00-d0b5-11ea-816a-2a8149a484ff.png" height="300" width="1100">

* If you click on these lines you get the log message displayed. (You can move these log messages freely and can close them by pressing 'x'): 
<img src="https://user-images.githubusercontent.com/38442947/88633921-f5387f80-d0b5-11ea-8c8e-11d436652a10.png" height="300" width="700">

## Loading and unloading of data into the database
* Click the field for the workload settings:
<img src="https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png" height="96" width="192">

* Select in the workload setting the data you want to load. The data consists of the binary tables for the selected workload/benchmark:
<img src="https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png" height="300" width="300">

## Start a workload
* Click the field for the workload settings:
<img src="https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png" height="96" width="192">

* First you need to load the data (binary tables) for the workload you want to run. If you want to run a mix of workloads (for example TPC-H and TPC-DS) you need to load for every workload the data. Otherwise, no binary tables are loaded and a start is not possible:
<img src="https://user-images.githubusercontent.com/38442947/88635676-39c51a80-d0b8-11ea-9559-0bf74a4b8d7a.png" height="300" width="300">

* Select the workload (or workloads) and define the number of requests per second that should be sent to every database. For that, you can enter a number or change the slider. Subsequently, click on 'Play': 
<img src="https://user-images.githubusercontent.com/38442947/88636138-cf60aa00-d0b8-11ea-8173-d5a9dd702731.png" height="300" width="430">

* If a workload is running the 'Play'-Button is green:
<img src="https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png" height="300" width="430">

## End a workload
* Click the field for the workload settings:
<img src="https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png" height="96" width="192">

* If the 'Play'-Button is green (so a workload is running) you can press stop (Delete al queries in the waiting queue):
<img src="https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png" height="300" width="430">

## Change a running workload
* Click the field for the workload settings:
<img src="https://user-images.githubusercontent.com/38442947/88635466-f8cd0600-d0b7-11ea-8884-4feac07ea336.png" height="96" width="192">

* The SQL-Queries which are sent to the database per second can be changed by using the slider or text input. :
<img src="https://user-images.githubusercontent.com/38442947/88636367-177fcc80-d0b9-11ea-9fcd-ed827d329e17.png" height="300" width="430">

* When the workload is activated, the detailed settings can be called up by switching tabs:
<img src="https://user-images.githubusercontent.com/38442947/88637436-709c3000-d0ba-11ea-8907-4b0efe6742a3.png" height="50" width="200">

* In the detailed settings, a weight can be set for each request in the workload using the slider or text input: 
<img src="https://user-images.githubusercontent.com/38442947/88636750-9d9c1300-d0b9-11ea-97c5-22a2c9f71b58.png" height="500" width="600">

**Be aware, if you started your workload with a high frequency it is possible that the queue with all the queries that the worker uses to send the request to the database is very large. The new distribution of the queries defined by the new workload setting will take action until all queries from the time before the change of the settings are processed by the worker. All queries a process in LIFO. If you want to let the new distribution take immediate effect you need to restart the workload.**

## Edit the displayed metrics
* Depending on which monitoring page (Overview, Comparison, and Workload Analysis) is currently open, it can be edited by pressing the gear:
<img src="https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png" height="250" width="135">

* For the respective page, the metrics can be selected and deselected by pressing the 'eye':
<img src="https://user-images.githubusercontent.com/38442947/88639232-d5588a00-d0bc-11ea-85f3-e34de0f7af45.png" height="300" width="475">

## Edit the displayed databases
* Depending on which monitoring page (Overview, Comparison, and Workload Analysis) is currently open, it can be edited by pressing the gear:
<img src="https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png" height="250" width="135">

* For the respective page, the databases can be selected and deselected by pressing the 'eye':
<img src="https://user-images.githubusercontent.com/38442947/88639232-d5588a00-d0bc-11ea-85f3-e34de0f7af45.png" height="300" width="475">

## Setting the continuous-time and update intervals
* Depending on which monitoring page (Overview, Comparison, and Workload Analysis) is currently open, it can be edited by pressing the gear:
<img src="https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png" height="250" width="135">

* Select the 'Time Range' tab:
<img src="https://user-images.githubusercontent.com/38442947/88639734-63cd0b80-d0bd-11ea-965a-48d268c903e1.png" height="80" width="600">

* The observed period can be set to the desired value using the 'Observed Time Range' dropdown:
<img src="https://user-images.githubusercontent.com/38442947/88640290-10a78880-d0be-11ea-83c9-b11b42310549.png" height="300" width="200">

*The update interval can be set through the 'Aggregation Interval' dropdow (the possible intervals differ depending on the observed period):
<img src="https://user-images.githubusercontent.com/38442947/88640426-40569080-d0be-11ea-8187-e82e871e07ff.png" height="300" width="250">

* If a static query is currently being carried out, then 'SET CONTINUOUS TIME RANGE' must be pressed (otherwise, the update happens automatically):
<img src="https://user-images.githubusercontent.com/38442947/88643062-86612380-d0c1-11ea-9fbf-52a958bac87d.png" height="80" width="600">

* The green point behind 'Continuous Range' shows whether a continuous query of the database data is currently taking place (
Continuous means that the data is updated at regular intervals): 
<img src="https://user-images.githubusercontent.com/38442947/88639923-9d9e1200-d0bd-11ea-97e5-df7e2206414c.png" height="150" width="650">

## Setting static time periods
* Depending on which monitoring page (Overview, Comparison, and Workload Analysis) is currently open, it can be edited by pressing the gear:
<img src="https://user-images.githubusercontent.com/38442947/88638946-7561e380-d0bc-11ea-96ae-bdb2d91e21a3.png" height="250" width="135">

* Select the 'Time Range' tab:
<img src="https://user-images.githubusercontent.com/38442947/88639734-63cd0b80-d0bd-11ea-965a-48d268c903e1.png" height="80" width="600">

* Switch to the page for editing static periods below:
<img src="https://user-images.githubusercontent.com/38442947/88641035-f3bf8500-d0be-11ea-8d10-24ad5606958d.png" height="100" width="300">

* Specify start and end date and time (these must be in the past):
<img src="https://user-images.githubusercontent.com/38442947/88641446-83fdca00-d0bf-11ea-9ac5-da92d5abaabe.png" height="200" width="500">

* Specify the interval for aggregating the points:
<img src="https://user-images.githubusercontent.com/38442947/88641702-db9c3580-d0bf-11ea-959b-9086d5e7902a.png" height="300" width="150">

* click 'SET STATIC TIME RANGE':
<img src="https://user-images.githubusercontent.com/38442947/88642648-09ce4500-d0c1-11ea-9e98-160073c11776.png" height="80" width="500">

* The green point behind 'Static Range' shows that static diagrams are currently being displayed (static diagrams do not update automatically) 
<img src="https://user-images.githubusercontent.com/38442947/88642897-53b72b00-d0c1-11ea-884d-c320c8bb8349.png" height="80" width="300">









