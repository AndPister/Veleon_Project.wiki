
***
# I2C-Service
## Beschreibung
Im Zuge der Bachelorarbeit zur Realisierung der Steuerung des Fahrrads, wurde ein Service eingerichtet, welcher die Organisation des I2C-Busses. 

## Input

| Name      | Type   | Beschreibung                                                                  |
| --------- | ------ | ------------------------------------------------------------------------------|
| send_true | bool   | "true" wenn Daten an ein Teilnehmer gesendet werden sollen                    |
| reqdata   | int8[] | Beinhaltet die zu sendenden Daten. Es dürfen maximal 32 Byte gesendet werden! |
| deviceID  | int8   | Beinhaltet die ID des zu verbindenden Teilnehmers                             |

## Output

| Name   | Type   | Beschreibung                                     |
| ------ | ------ | ------------------------------------------------ |
|resdata | int8[] | Beinhaltet die vom Teilnehmer empfangenen Daten. |
***

