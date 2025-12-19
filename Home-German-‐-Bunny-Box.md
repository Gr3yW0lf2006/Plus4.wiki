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
<br/>
1. In PRINT_START müssen wir die Logik zur Box-Erkennung ändern:
<br/><br/>

```diff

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

```
<br/>
2. In `Pause`<br/>
<br/>

```diff

[gcode_macro PAUSE]
rename_existing: BASE_PAUSE
gcode:

(...)

        SET_IDLE_TIMEOUT TIMEOUT=86400
        SET_STEPPER_ENABLE STEPPER=extruder enable=0
-        {% set slot_sync = printer.save_variables.variables.slot_sync|default("slot-1") %}
-        {% if printer['box_stepper ' ~ slot_sync] %}
-            SET_STEPPER_ENABLE STEPPER='box_stepper '{slot_sync} enable=0
+        {% if printer.mmu.sync_drive %}
+            {% set slot_sync = printer.mmu.tool|default("-1") %}
+            {% if printer.mmu.tool == 0 %}
+                SET_STEPPER_ENABLE STEPPER='stepper_mmu_gear' enable=0
+            {% elif printer.mmu.tool > 0 %}
+                SET_STEPPER_ENABLE STEPPER=('stepper_mmu_gear_' ~ {slot_sync}) enable=0
        {% endif %}

```
<br/>
3. In `Resum_Print`<br/>
<br/>

```diff
[gcode_macro RESUME_PRINT]
    
    (...)

    {% if printer['pause_resume'].is_paused|int == 1 %}
-        {% if printer.save_variables.variables.box_count >= 1 and printer.save_variables.variables.enable_box == 1 and printer.save_variables.variables.is_tool_change == 1 %} 
+        {% if printer.mmu.num_gates >= 4 and printer.mmu.enabled and printer.save_variables.variables.is_tool_change == 1 %} 
            SET_IDLE_TIMEOUT TIMEOUT={printer.configfile.settings.idle_timeout.timeout}
            MOVE_TO_TRASH
            {% if etemp > 0 %}
                M109 S{etemp|int}
            {% endif %}
            M83
            RESTORE_GCODE_STATE NAME=PAUSEPARK2 MOVE=1 MOVE_SPEED=200                            
            RESTORE_GCODE_STATE NAME=PAUSE MOVE=1 MOVE_SPEED=15
            BASE_RESUME  
        {% else %}
            SET_IDLE_TIMEOUT TIMEOUT={printer.configfile.settings.idle_timeout.timeout}
            {% if etemp > 0 %}
                M109 S{etemp|int}
            {% endif %}
-            {% if printer.save_variables.variables.box_count >= 1 %} 
+            {% if printer.mmu.num_gates >= 4 %} 
                SAVE_VARIABLE VARIABLE=retry_step VALUE=None
            {% endif %}
    
    (...)

```
<br/>
4. In `Resume` <br/><br/>

```diff

[gcode_macro RESUME]
rename_existing: BASE_RESUME
gcode:    
    {% if printer['pause_resume'].is_paused|int == 1 %}
-        {% if printer.save_variables.variables.box_count >= 1 %} 
+        {% if printer.mmu.num_gates >= 4 %} 
-            {% if printer.save_variables.variables.enable_box == 1 %}
+            {% if printer.mmu.enabled %}
                TRY_RESUME_PRINT
            {% else %}
                {% if printer['hall_filament_width_sensor'].Diameter > 0.5 %}
                    RESUME_PRINT
                {% else %}
                    M118 Printer resume failed
                {% endif %}
            {% endif %}
        {% else %}
            {% if printer['hall_filament_width_sensor'].Diameter > 0.5 %}
                RESUME_PRINT
            {% else %}
                M118 Printer resume failed
            {% endif %}
        {% endif %}
    {% endif %}

```

</details>

<details>
<summary> Temperatur- und Fechtigkeitssensor der Box</summary>
<br/>
Die Qidi Box verfügt über einen AHT20_F-Temperatursensor, der leider nicht mit den standardmäßigen AHT10- oder AHT20-Treibern kompatibel ist, die in Klipper verfügbar sind und in einigen Szenarien zu Abstürzen führen kann.

Verbinde dich einfach per SSH mit deinem Drucker und führe Folgendes aus:

```
cd /home/pi/klipper/klippy/extras

cp aht20_f.py aht20_f.py.bak

wget https://raw.githubusercontent.com/Wazzup77/Happy-Hare-Plus4-Configs/main/aht20_f.py

```
<br/>
Wenn du Qidis Klipper verwendest, sind keine weiteren Schritte erforderlich.

Wenn du das Standard-Klipper oder eine andere Klipper-Variante nutzt, musst du `[aht20_f]` zu `klipper/klippy/extras/temperature_sensors.cfg` hinzufügen.
</details>

<details>
<summary>Web-Interface</summary>
Wenn du einen eigenen Abschnitt in der Weboberfläche deines Druckers haben möchtest, installiere Baseline Fluidd oder Mainsail, da beide Happy Hare (HH) bereits integriert haben.
Dies kannst du über kiauh erledigen, das auf Qidi-Druckern bereits vorinstalliert ist.
<br/>
Du startest kiauh ganz einfach per SSH indem du

```
./kiauh/kiauh.sh
```

eingibst.
<br/>


# Achtung!!
Keine anderen Komponenten außer FLUIDD updaten!!


</details>

<details>
<summary> TODO - Anleitung zum Kalibrieren!</summary>
</details>


***
## Weitere Hilfe

Unterstützung und Hilfe findest du in der [offiziellen Happy Hare Dokumentation](https://github.com/moggieuk/Happy-Hare/wiki)
***
> [!CAUTION]
> Nur für erfahrene Benutzer!!
