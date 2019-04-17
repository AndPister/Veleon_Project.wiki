Dieser Styleguide wurde explizit für das Veleon-Projekt entwickelt. Er beinhaltet die Benennung der Nodes, Topics, sowie die Benennung
der Parameter. Er befasst sich nicht mit dem Programmierstil innerhalb der
Nodes. Hierfür wird auf den StyleGuide von ROS verwiesen.
Generell werden alle Benennungen innerhalb des Systems kleingeschrieben und in englischer
Sprache verfasst. Leerzeichen sind durch Unterstriche (_) zu ersetzen. Untergliederungen
sind durch Slash (/) zu kennzeichnen. Ebenso ist darauf zu achten, dass alle
Namen sinnig vergeben sind.
* Benennung von Scripten/Nodes:
Wird ein Node eigenständig aufgerufen, muss der Name wiedergeben, welche Aufgabe
der Node im System hat. Bspw. Wird der Node dazu Verwendet die Sensordaten
eines Lidar-Sensors einzulesen, wäre der Name scandata_lidar denkbar.
Wird ein Node rekursiv aufgerufen, setzt sich der Name aus dem Elternnode und
dem aufgerufenen Node zusammen. Bspw. scandata_lidar wird vom Node tf_coordinates
verwendet um die Daten einzulesen, so wäre der Name des Nodes nun
tf_coordinates/scandata_lidar. scandata_lidar ist an dieser Stelle der aufgerufene
Node und tf_coordinates der Elternnode.
* Benennung von Topics:
Topics sind in mit dem Inhalt der Message zu benennen. Zudem starten sie immer
mit dem Namen des Nodes, welches dieses published. Am Ende des Namens ist
ein _msg aufzuführen. Bspw. würde die Message des Nodes scandata_lidar scan-
data_lidar/scandata_msg heiÿen. An dieser Stelle ist ebenfalls zu vermerken, die
Rekursivität des Nodes ist bei der Benennung der Topics mit aufzuführen.
* Bennenung von Parametern:
Parameter sind in mit deren Funktion zu benennen. Zudem starten sie immer mit
dem Namen des Nodes, welches diesesn verwendet. Am Ende des Namens ist ein
_param aufzuführen. Bspw. würde der Parameter für den ComPort des Nodes scan-
data_lidar scandata_lidar/comport_param heiÿen. An dieser Stelle ist ebenfalls zu
vermerken,dass die Rekursivität des Nodes bei der Benennung der Parameter mit
aufzuführen ist.