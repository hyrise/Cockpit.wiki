# Highlevel Komponenten Architektur

![Architektur](images/Architektur_v2.png)

Die Architektur wird iterativ erweitert.

# Highlevel Overview Backend

![Component Diagram](images/Architecture_Overview.png)

# Componenten Diagramm 

![Component Diagram](images/Component_Diagram.png)

# Class Diagram

![Component Diagram](images/Class_Diagram_Hyrisecockpit.png)

# Add Database

![Component Diagram](images/Sequence_Diagram_Add_Database.png)


# Workload execution
## High-Level Overview

![Component Diagram](images/Sequence_Diagram_high_level_overvie_workload_execution.png)

### Manager Side 

![Component Diagram](images/Sequence_Diagram_workload_execution_manager_side.png)

### Generator Side

![Component Diagram](images/Sequence_Diagram_workload_execution_generator_side.png)


# Vokabular

### Workload
Eine Multimenge von Queries (inkl. Reihenfolge und Duplikaten), optional auch mit Zeitstempeln

### Workers
Process listening for jobs in a given queue.

### Task
A [picklable](https://docs.python.org/3.6/library/pickle.html) function executed by a worker.

### Job
A container holding data relevant to a task (such as timestamps when it was created, started being executed, finished, whether it was successful or not).