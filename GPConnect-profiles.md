| Profile       | action        | fhir module  |     fhir2 module | notes         |
| ------------- |:-------------:| ------------:| ----------------:|---------------|
| patient       | find          |         **y**| **n**(pending pr)||          
| patient       | get           |         **y**|             **y**||
| patient       | $gpc.registerpatient| **y** *|             **n**|implemented under POST|
| patient       | $gpc.getstructuredrecord| **n** *|             **n**|individual resources implemented|
| practitioner  | find          |         **y**|             **y**|
| practitioner  | get           |         **y**|             **y**|
| organization  | find          |         **n**|             **n**|
| organization  | get           |         **n**|             **n**|
| appointment   | get           |         **n**|             **n**|
| appointment   | update        |         **n**|             **n**|
| appointment   | create        |         **n**|             **n**|
| slot          | search        |         **n**|             **n**|
|/Patient/{id}/Appointment| get |       **n** *|             **n**|same implementation as appointment search|