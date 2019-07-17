# Übersicht
Das Core_PKG beinhaltet alle basisrelevanten Nodes des Fahrrads. Hierzu zählen:
* Core_info_node
* Motion_controlle_node
* Teleoperation_node

***

# Core_info_node
Der Core_info_node ermöglicht die Feststellung der Verwendeten Ressourcen des Raspberry Pi über ROS.
## Topics
### Output
| Name                  | Type    | Beschreibung                                    |
| --------------------- | ------- | ----------------------------------------------- |
| /core_info/core_usage | Float32 | Beschreibt die Aktuelle CPU-Auslastung des PI's |

## Parameter
### Input
| Name                        | Type | Beschreibung                                                           |
| --------------------------- | ---- | ---------------------------------------------------------------------- |
| /core_info/core_info_enable | bool | Ist er auf "true", oder nicht vorhanden, werden die Daten gepublished. |

***
# Motion_controlle_node
Der Motion_controlle_node beinhaltet die Algorithmen des verwendeten Differentialantriebes, sowie die Begrenzung des Lenkwinkels.
Beschreibende Topics und Parameter:
* phi_dot

## Topics
### Input
| Name     | Type  | Beschreibung                                     |
| -------- | ----- | ------------------------------------------------ |
| /cmd_vel | twist | Beschreibt die Fahrtvorgabe der Pfadplanung      |
| /tele_op | twist | Beschreibt die Fahrtvorgabe der XBox-Controllers |

**Detailbeschreibung des Topics "/tele_op" und "/cmd_vel":**

| Messagewert | Variable der Beeinflussung                         |
|------------ | -------------------------------------------------- |
| linear.x    | Beeinflussung der translatorischen Geschwindigkeit |
| angular.z   | Beeinflussung der rotatorischen Geschwindigkeit    |

### Output
| Name     | Type      | Beschreibung                                     |
| -------- | --------- | ------------------------------------------------ |
| phi_dot  | float32[] | Wiedergabe der berechneten Radgeschrindigkeiten  |

## Parameter 
### Input
| Name                        | Type | Beschreibung                                                           |
| --------------------------- | ---- | ---------------------------------------------------------------------- |
| /autonomDrive | bool | Ist er auf "false", oder nicht vorhanden, werden wird das Topic "/tele_op" zum steuern der Motoren verwendet. |
| /emergancy_stopp | bool | Ist er auf "true", werden die Fahrtvorgaben auf 0 m/s gesetzt. |

*** 

# Teleoperation_node
Der Teleoperation_node verarbeitet die vom Joy_Pkg empfangenen Daten, un wandelt sie innerhalb der angegebenen Parameter in die Fahrt- und Aktionsvorgaben des über den XBox-Controllers eingegebenen Werte um.
Beschreibende Topics und Parameter:
* phi_dot

## Topics 
### Input
| Name     | Type  | Beschreibung                                            |
| -------- | ----- | ------------------------------------------------------- |
| /joy     | joy   | Beschreibt die durch den joy_node sensorierten Eingaben |

### Output
| Name     | Type      | Beschreibung                                     |
| -------- | --------- | ------------------------------------------------ |
| /tele_op | twist     | Wiedergabe der berechneten Radgeschrindigkeiten  |

**Detailbeschreibung des Topics "/tele_op":**

| Joystick | Bewegungsrichtung | Variable der Beeinflussung                         | Messagewert |
| -------- | ----------------- | -------------------------------------------------- |------------ |
| Rechts   | hoch-runter       | Beeinflussung der translatorischen Geschwindigkeit | linear.x    |
| Links    | rechts-links      | Beeinflussung der rotatorischen Geschwindigkeit    | angular.z   |

## Parameter
### Output
| Name                        | Type | Beschreibung                                                           | Taster | Farbe |
| --------------------------- | ---- | ---------------------------------------------------------------------- | ------ | --- |
| /autonomDrive | bool | Gibt über "true" wieder, ob der Automatikmodus aktiv ist | A | Grün |
| /emergancy_stopp | bool | Bewirkt ein sofortiges abschalten der Fahrtvorgabe | B | Rot |
| /stopp    | bool | Bewirkt ein sicheres abstoppen des Fahrrads | X | Blau |