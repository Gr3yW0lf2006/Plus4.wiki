# KAMP Purging aktivieren

KAMP Purging zieht eine einzelne kurze Linie von etwa 30 mm Länge, 2 mm Breite und 0,8 mm Höhe nahe der vorderen linken Ecke des Bereichs, den das Modell einnehmen wird.

Dies erfüllt einen ähnlichen Zweck wie die Standard-Qidi-Purge-Muster, indem die Düse kurz vor dem Start des ersten Druckobjekts von austretendem Material befreit wird.

Die KAMP-Purge-Linie verwendet ungefähr die gleiche Menge Filament wie das Standard-Qidi-Purge-Muster.

Die Hauptkritik am Standard-Qidi-Purge-Muster ist, dass es schwer sauber zu entfernen sein kann. Dies kann dazu führen, dass die Bauplatte übermäßig berührt wird, möglicherweise mit fettigem Rückstand von den Fingern. Dies kann wiederum die Haftung der Oberfläche für zukünftige Drucke beeinträchtigen, bis die Platte erneut gereinigt/gewaschen wird.

Die KAMP-Purge-Linie ist dicker und kürzer, wodurch sie sich leicht mit dem Fingernagel von der Bauplatte abziehen lässt, was den Kontakt mit der Bauplatte reduziert.

### Wie du sie aktivierst

Durch die folgenden Schritte wird das `LINE_PURGE`-Macro in Klipper aktiviert, das wir später verwenden werden.

Zuerst müssen wir die Datei `KAMP_Setting.cfg` bearbeiten, die sich im gleichen Verzeichnis wie `printer.cfg` befindet.
<br/>
<br />
<img width="1063" height="551" alt="Finding_Kamp_Settings_Cfg_File" src="https://github.com/user-attachments/assets/b4d4580e-fd98-43b9-96c3-724b991371b5" />
<br/>
<br/>
entferne die Raute `#` vor `[include ./KAMP/Line_Purge.cfg]`.
<br/>
> [!TIP]
>Wenn du vorhast, mit TPU zu drucken, empfehle ich außerdem, die Einstellung variable_flow_rate auf den Wert 4 zu ändern. Der Standardwert von 12 ist hier für TPU (und möglicherweise auch für einige andere Filamenttypen) viel zu hoch und kann zu Austreten von Material und Problemen mit dem Extruder führen.
<br/>
# Drucker neu starten
Wenn du die Dateien über Fluidd bearbeitet hast, benutze den orangenen `"Save & Restart"`-Button oben.
<br/>
<br/>
<img width="1844" height="927" alt="Uncomment-Line-Purge" src="https://github.com/user-attachments/assets/a406fe12-2492-47cf-ab62-0ea0976d58ff" />
<br/>
# Bearbeiten des Start-G-Codes des Druckers im Slicer
Das Standard-Qidi-Purge-Muster wird durch eine Reihe von Zeilen in der Definition des Start-G-Codes des Druckers im Slicer erzeugt.

Der G-Code des Qidi-Purge-Musters sieht ungefähr so aus:
```
G0 Z[initial_layer_print_height] F600
G1 E3 F1800
G1 X{(min(print_bed_max[0] - 12, first_layer_print_min[0] + 80))} E{85 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 2} E{2 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0)} E{85 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 85} E{83 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 2} E{2 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 3} E{82 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 3} Z0
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 6}
```
>[!TIP]
>Wenn du dich anfangs nicht sicher fühlst, die Zeilen zu löschen, kannst du sie durch Voranstellen eines `;` „auskommentieren“. Später kannst du sie jederzeit löschen, wenn du möchtest.<br/>
><img width="981" height="388" alt="437452515-27d019e0-df54-4b2e-8b2d-60c55d50d296" src="https://github.com/user-attachments/assets/e6a47121-2439-46af-b77d-268c09ee2a22" />
<br/>
Wir möchten diese Zeilen entfernen und stattdessen LINE_PURGE an ihrer Stelle einfügen, wie folgt.
<br/>
<br/>
<img width="1426" height="612" alt="Adding_Line_Purge_Gcode" src="https://github.com/user-attachments/assets/25868426-4419-406b-a233-67cc9bbf3455" />
<br/>
<br/>
Starte Klipper neu. Nun hast du eine leicht zu entfernende Purge-Linie, die weniger Platz auf der Bauplatte beansprucht.
