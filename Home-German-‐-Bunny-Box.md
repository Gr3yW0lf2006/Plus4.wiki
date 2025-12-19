> [!CAUTION]
> Die benötigten Daten bitte unbedingt von der [Originalseite](https://github.com/Wazzup77/Bunny-Box/tree/main/Plus4#additional-help) herunterladen!!

## Installation

<details>

<summary>manuelle Installation</summary>

1. Kopiere die Konfigurationen (Ordner `mmu` und `bunnybox_macros.cfg`) in den Konfigurations-Ordner deines Druckers.

2. Füge die Adresse deiner Box in mmu/base/mmu.cfg ein. Dazu verbinde dich über SSH mit deinem Drucker und führe
```
ls /dev/serial/by-id/*
```
aus:<br/>
<br/>Dies gibt dir eine Liste der USB-Geräte. Es sollte ungefähr so aussehen:
```
/dev/serial/by-id/usb-Klipper_QIDI_BOX_V1_1.1.1_xxxxxxxxxxxxxxxxxxxxxxxxxx
```
Kopiere diesen Wert in deine `mmu.cfg` in das `serial:`-Feld und ersetze damit den alten Wert.

3. Installiere Happy Hare aus dem [WIP Plus4-Repository](https://github.com/Wazzup77/Happy-Hare). Dazu verbinde dich über SSH mit deinem Drucker und führe aus:
```
git clone https://github.com/Wazzup77/Happy-Hare.git
```
4. Lass das Installations-Script `Happy-Hare/install.sh` laufen und hoffe, daß alles glatt geht
```
./Happy-Hare/install.sh
```
5. Füge `mmu__revision = 0` in der `saved_variables.cfg` hinzu.
```
echo "mmu__revision = 0" >> printer_data/config/saved_variables.cfg
```
6. Start klipper neu
```
sudo service klipper restart
```
</details>
<details>

<summary>Änderungen in der `printer.cfg`</summary>

Entferne das Standard-Box-Konfig-Include von Qidi: `[include box.cfg]`

Füge `[include bunnybox_macros.cfg]` ganz oben hinzu.

Entferne den Abschnitt `[hall_filament_width_sensor]`. Dieser wird jetzt über Happy Hare definiert und konfiguriert.

Stelle sicher, dass die Happy Hare-Dateien während der Installation eingebunden wurden: `[include mmu/base/*.cfg]`.

</details>
<details>
<summary>Anderungen in der `[gcode_macro.cfg]`</summary>
1. In PRINT_START müssen wir die Logik zur Box-Erkennung ändern:

````
[gcode_macro PRINT_START]
gcode:
[...]
-    {% if printer.save_variables.variables.box_count >= 1 %} 
+    {% if printer.mmu.num_gates >= 4 %} 
        SAVE_VARIABLE VARIABLE=load_retry_num VALUE=0 # saved variables probably need a rework
        SAVE_VARIABLE VARIABLE=retry_step VALUE=None
        SAVE_VARIABLE VARIABLE=is_tool_change VALUE=0
        {% for i in range(16) %}
            SAVE_VARIABLE VARIABLE=runout_{i} VALUE=0
            G4 P100
        {% endfor %}
        SAVE_VARIABLE VARIABLE=extrude_state VALUE=-1
-        {% if printer.save_variables.variables.enable_box == 1 %}
+        {% if printer.mmu.enabled %}
            BOX_PRINT_START EXTRUDER={extruder} HOTENDTEMP={hotendtemp}
            M400
            EXTRUSION_AND_FLUSH HOTEND={hotendtemp}
        {% endif %}
[...]

````



</details>