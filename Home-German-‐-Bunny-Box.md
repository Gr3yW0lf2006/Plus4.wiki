# Installation
> [!IMPORTANT]
> Entferne sämtliches Filament aus der Box, bevor du beginnst. Sobald Happy Hare installiert ist, kannst du kein Filament mehr laden oder entladen, bis die Kalibrierung abgeschlossen ist. Außerdem muss die Getriebekalibrierung durchgeführt werden, während das Filament bündig am Gate abgeschnitten ist – also nicht vollständig eingeführt. Entlade daher jetzt jedes Gate, solange noch die originale Qidi-Firmware die Kontrolle hat.

## automatische Installation

Der einfachste Weg, Happy Hare auf deinem Qidi Plus4 zu installieren, ist die Verwendung des bereitgestellten automatisierten Skripts.

1. Verbinde dich per SSH mit deinem Drucker.
2. Lade das Skript herunter und führe es aus: 


```
wget -qO - https://raw.githubusercontent.com/Wazzup77/Bunny-Box/refs/heads/main/Plus4/install-bb-p4.sh | bash
```

Das Skript erstellt eine Sicherung deiner Konfigurationen, lädt die erforderlichen Dateien herunter, fordert dich zur Eingabe deiner Serien-ID auf und installiert Happy Hare automatisch. Vergiss nicht, die Maschinen-G-Codes in deinem Slicer zu aktualisieren und die dafür [bereitgestellten G-Codes](https://github.com/Gr3yW0lf2006/Plus4/wiki/Maschinen-GCodes) zu verwenden.
> [!CAUTION]
> Das Installationsprogramm kalibriert deine MMU nicht. Nach der Installation musst du unbedingt eine Kalibrierung durchführen, bevor du den ersten Druck > startest – siehe [„KALIBRIERUNG — VOR DER ERSTEN VERWENDUNG ZWINGEND ERFORDERLICH“](#my-custom-anchor-point) am Ende dieser Anleitung.

Dies ist der Schritt, der am häufigsten übersehen wird.

## RÜCKKEHR ZUR ORIGINALFIRMWARE

Das Installationsskript dient gleichzeitig als Deinstallationsskript. Wenn du es auf einem Drucker erneut ausführst, auf dem BunnyBox bzw. Happy Hare bereits installiert ist, wird dir eine Option zum Zurücksetzen bzw. Wiederherstellen des Originalzustands angeboten.
<br />
````
wget -qO - https://raw.githubusercontent.com/Wazzup77/Bunny-Box/refs/heads/main/Plus4/install-bb-p4.sh | bash
````

Wenn das Menü erscheint, wähle „2) Revert to stock“ (Zur Originalfirmware zurückkehren). Das Skript wird dann:
+ `printer.cfg` und `gcode_macro.cfg` aus dem ältesten backup_hh_*-Verzeichnis wiederherstellen (deinem Snapshot vor der Installation)
+ die aktuelle `bunnybox_macros.cfg` sowie den Ordner` mmu/` in ein neues Verzeichnis `backup_revert_<Zeitstempel>`/ verschieben, sodass die Rückkehr zur Originalfirmware bei Bedarf wieder rückgängig gemacht werden kann,
+ den Eintrag `mmu__revision` aus der Datei `saved_variables.cfg` entfernen und
+ Klipper und Moonraker mit `sudo systemctl restart klipper` neu starten oder alternativ den Drucker aus- und wieder einschalten (Power Cycle).

## Automatisierte Rückkehr zur Originalfirmware (für Skripte ohne Benutzereingabe).
Wenn du die Wiederherstellung aus einem anderen Skript heraus aufrufen möchtest, übergib den Parameter `--revert`, um das Menü vollständig zu überspringen:
````
# Standalone (one-liner)
wget -qO - https://raw.githubusercontent.com/Wazzup77/Bunny-Box/refs/heads/main/Plus4/install-bb-p4.sh | bash -s -- --revert

# Or from a cloned repo
./install-bb-p4.sh --revert
````
Verwende `--help`, um alle verfügbaren Optionen (Flags) anzuzeigen.

Die Wiederherstellung belässt das geklonte Repository `~/Happy-Hare/` sowie das benutzerdefinierte Modul `aht10.py` auf dem Datenträger. Diese sind unbedenklich, solange in der `printer.cfg` nicht mehr auf sie verwiesen wird.



> [!CAUTION]
> Die benötigten Daten bitte unbedingt von der [Originalseite](https://github.com/Wazzup77/Bunny-Box/tree/main/Plus4#additional-help) herunterladen!!


<br/>
<br/>




## manuelle Installation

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

***

<details>

<summary>Änderungen in der `printer.cfg`</summary>

Entferne das Standard-Box-Konfig-Include von Qidi: `[include box.cfg]`

Füge `[include bunnybox_macros.cfg]` ganz oben hinzu.

Entferne den Abschnitt `[hall_filament_width_sensor]`. Dieser wird jetzt über Happy Hare definiert und konfiguriert.

Stelle sicher, dass die Happy Hare-Dateien während der Installation eingebunden wurden: `[include mmu/base/*.cfg]`.

</details>

***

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
+            {% endif %}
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

***

<details>
<summary> Temperatur- und Fechtigkeitssensor der Box</summary>
<br/>
Die Qidi Box verfügt über einen AHT20_F-Temperatursensor, der leider nicht mit den standardmäßigen AHT10- oder AHT20-Treibern kompatibel ist, die in Klipper verfügbar sind und in einigen Szenarien zu Abstürzen führen kann.

Verbinde dich einfach per SSH mit deinem Drucker und führe Folgendes aus:

```
cd /home/mks/klipper/klippy/extras

wget https://raw.githubusercontent.com/Wazzup77/Happy-Hare-Plus4-Configs/main/aht20_f.py

```
<br/>
Wenn du Qidis Klipper verwendest, sind keine weiteren Schritte erforderlich.

Wenn du das Standard-Klipper oder eine andere Klipper-Variante nutzt, musst du `[aht20_f]` zu `klipper/klippy/extras/temperature_sensors.cfg` hinzufügen.
</details>

***
<details>
<summary>Moonraker-Änderungen</summary>
<br/>
Du solltest unbedingt den Update-Manager in Monnraker ausschalten, um unerwünsche Updates von deinem Drucker fern zu halten!

Dazu einfach den Eintrag in der monnraer.cfg auskommentieren

```
[update_manager happy-hare]
type: git_repo
path: ~/Happy-Hare
origin: https://github.com/moggieuk/Happy-Hare.git
primary_branch: main
managed_services: klipper
````

```
#[update_manager happy-hare]
#type: git_repo
#path: ~/Happy-Hare
#origin: https://github.com/moggieuk/Happy-Hare.git
#primary_branch: main
#managed_services: klipper
````

</details>

***
### Wenn du es bis hier hin geschafft hast, sollte die Hardware funktionieren. Der Grund, warum du aber noch immer nicht drucken kannst, liegt einfach daran, daß die Kalibration noch fehlt!
<br/>
<a name="my-custom-anchor-point"></a>

# KALIBRIERUNG — VOR DER ERSTEN VERWENDUNG ZWINGEND ERFORDERLICH
Detailiertere Anweisungen auf englisch findest du direkt bei [Happy Hare](https://github.com/moggieuk/Happy-Hare/wiki/MMU-Calibration-TypeB).

<br/>


> [!IMPORTANT]
> Beim erstmaligen Kalibrieren musst du die Schritte in der vorgeschriebenen Reihenfolge ausführen. Nach Abschluss kannst du einzelne Schritte erneut kalibrieren, beachte jedoch, dass sich einige Kalibrierungsänderungen auf andere auswirken. Wenn du z. B. die Getriebe kalibrierst, musst du anschließend den Encoder und die Schlauchlänge neu kalibrieren.

Alle folgenden Schritte machst du direkt an deiner Box und in der gcode-Konsole des Webinterfaces.
Du kannst jeden einzelnen Ausgang (Gate) einzeln kalibrieren, daher ist auch die individuelle Änderung der Länge der PTFE-Schäuche kein Problem.

> [!NOTE]
> Auch wenn die einzelnen Antriebe gleich aussehen, empfiehlt es sich, jeden einzeln zu kalibrieren, um etwaige Ungleichheiten auszuschalten.

<details>
<summary>Schritt 1 - Antrieb/Getriebe kalibrieren</summary>
In diesem Schritt stellst du lediglich sicher, dass der Getriebeschrittmotor tatsächlich 100 mm Filament fördert, wenn der Befehl erfolgt, 100 mm zu bewegen.
<br/>
<br/>

**Ablauf:**

<br/>
Wähle den ersten Ausgang aus (Gate 0)

```
MMU_SELECT GATE=0
```
Jetzt wills du das Filament zu einem Punkt bringen, an dem du es auch sehen kannst. Entferne dafür den Schlauch vom ersten Ausgang und bewege das Filament mit
```
MMU_TEST_MOVE MOVE=50
```
soweit, bis du es siehst. Schneide das Filament jetzt glatt an der Box ab. mit dem Befehl

```
MMU_TEST_MOVE MOVE=100
```
lässt du jetzt 100mm Filament fördern und misst die geförderte Länge mit einem lineal oder Maßband ab.
Die gemessene Länge (z.b. 102,5mm) gibst du jetzt mit

```
MMU_CALIBRATE_GEAR MEASURED=102.5
```
ein

diesen Vorgang kannst du jetzt für die anderen 3 Ausgänge wiederholen, indem du einfach mit
```
MMU_SELECT GATE=
```

die Ausgänge wechselst (`gate 0` - `gate 3`)
</details>

<details>
<summary>Schritt 2 - Encoder kalibrieren</summary>
Nachdem du Schritt 1 erfolgreich abgeschlossen hast, wird der Encoder kalibriert. Dazu kannst du alle Schäuche wieder mit deiner Box verbinden.
<br/>
Wähle jetzt wieder den Ausgang 1/Gate0 mit

```
MMU_SELECT GATE=0
```
aus.
<br/>
Lade jetzt das Filament so lange mit

```
MMU_TEST_MOVE MOVE=50
```

bis du es im Schlauch zwischen Encoder(Hub) und Drucker siehst.
<br/>
Dann gib in der gcode-Konsole das Kommando
```
MMU_CALIBRATE_ENCODER
```
ein.
<br/>
Du solltest dann so eine ähnliche Ausgabe sehen
```
    Calibrating over 400mm...
      + counts: 368
      - counts: 368
      + counts: 369
      - counts: 369
      + counts: 369
      - counts: 369
    Load direction:   mean=368.67 stdev=0.58 min=368 max=369 range=1
    Unload direction: mean=368.67 stdev=0.58 min=368 max=369 range=1
    Before calibration measured length: 394.47mm
    Calculated resolution of the encoder: 1.085049 (currently: 1.094543)
    Encoder calibration has been saved
```

</details>
<details>
<summary>Schritt 3 - Kalibrieren der Schlauchlänge</summary>
<br/>
Hier kannst du die Länge deines Bowdenzugs vom MMU-Gate bis zum Eingang des Extruders kalibrieren. Das ist wichtig, weil es der MMU ermöglicht, das Filament über diese Strecke mit hoher Geschwindigkeit zu bewegen, bevor der kompliziertere Teil der Ladeabfolge beginnt.

Um diesen Prozess zu beschleunigen, musst du der Kalibrierungsroutine einen Hinweis geben, wie weit der Extruder entfernt ist (ohne die tatsächliche Entfernung zu überschreiten). Eine gute Faustregel ist, den Abstand vom Ausgang des Selektors bis zum Eingang deines Extruders manuell zu messen und davon 40–50 mm abzuziehen.

Ich habe bei meinem System ungefähr 1200 mm gemessen und gebe daher 1150 mm als Startwert an.

```
MMU_CALIBRATE_BOWDEN BOWDEN_LENGTH=1150
```

als Ausgabe erhälts du in etwa sowas:

```
Homing MMU... Tool T0 enabled 
Calibrating bowden length from reference Gate #0 
Tool T0 enabled 
Heating extruder to minimum temp (200.0) 
Finding extruder gear position (try #1 of 3)... 
Run Current: 0.21A Hold Current: 0.09A 
Run Current: 0.49A Hold Current: 0.09A 
Pass #1: Filament homed to extruder, encoder measured 683.5mm, filament sprung back 3.2mm 
- Bowden calibration based on this pass is 683.5 
Finding extruder gear position (try #2 of 3)... 
Run Current: 0.21A Hold Current: 0.09A 
Run Current: 0.49A Hold Current: 0.09A 
Pass #2: Filament homed to extruder, encoder measured 682.7mm, filament sprung back 3.2mm - Bowden calibration based on this pass is 682.7 
Finding extruder gear position (try #3 of 3)... 
Run Current: 0.21A Hold Current: 0.09A 
Run Current: 0.49A Hold Current: 0.09A 
Pass #3: Filament homed to extruder, encoder measured 683.9mm, filament sprung back 3.2mm
 - Bowden calibration based on this pass is 683.4 
Recommended calibration reference is 680.2mm. Clog detection length: 16.8mm 
Bowden calibration and clog detection length have been saved
```


</details>
<details>
<summary>Schritt 4 - Kalibrieren der einzelnen Ausgänge/Gate</summary>
<br/>
Dieser Schritt ermöglicht die Kalibrierung kleiner Unterschiede in der Rotationsstrecke zwischen den Gates und erspart dir, `MMU_CALIBRATE_GEAR` an jedem Gate ausführen zu müssen.

```
MMU_CALIBRATE_GATES GATE=xx
```

</details>
</details>

***

## UND JETZT - HAPPY PRINTING!!!!
***

## Weitere Dinge
<details>
<summary>Spoolman</summary>
<br/>
Um Spoolman zu integriegern, musst du einfach in der `mmu_parameters.cfg` den Wert 

```
spoolman_support: off
```
auf

```
spoolman_support: pull
```

ändern.
</details>


***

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

***

<details>
<summary>Slicer-Einstellungen</summary>

### Eigentlich keine besonderen Einstellungen notwendig
Die Modifikation ist so konzipiert, daß sie für den Slicer unsichtbar ist. Wenn dein g-code auf dem Standard-Plus 4 funktioniert, sollte er auch mit "Happy Hare" funktionieren.


### Grundsätzliche Orca-Slicer g-codes

<details>
<summary>MACHINE START G-CODE</summary>

```
PRINT_START BED=[bed_temperature_initial_layer_single] HOTEND=[nozzle_temperature_initial_layer] CHAMBER=[chamber_temperature] EXTRUDER=[initial_no_support_extruder]
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
M83
T[initial_tool]
M140 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
M141 S[chamber_temperature]
G4 P3000
G0 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0)} Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0)} Z5 F6000
G0 Z[initial_layer_print_height] F600
G1 E3 F1800
;Qidi purge line
G1 X{(min(print_bed_max[0] - 12, first_layer_print_min[0] + 80))} E{85 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 2} E{2 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0)} E{85 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 85} E{83 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 2} E{2 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 Y{max((min(print_bed_max[1] - 3, first_layer_print_min[1] + 80) - 85), 0) + 3} E{82 * 0.5 * initial_layer_print_height * nozzle_diameter[0]} F3000
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 3} Z0
G1 X{max((min(print_bed_max[0] - 12, first_layer_print_min[0] + 80) - 85), 0) + 6}
G1 Z1 F600
;Alternatively use KAMP purge line
;LINE_PURGE
SET_PRINT_STATS_INFO CURRENT_LAYER=1
```

</details>

<details>
<summary>MACHINE END G-CODE</summary>

```
DISABLE_BOX_HEATER
M141 S0
M140 S0
DISABLE_ALL_SENSOR
G1 E-3 F1800
G0 Z{max_layer_z + 3} F600
UNLOAD_FILAMENT T=[current_extruder]
G0 Y290 F12000
G0 X90 Y290 F12000
{if max_layer_z < max_print_height / 2}G1 Z{max_print_height / 2 + 10} F600{else}G1 Z{min(max_print_height, max_layer_z + 3)}{endif}
M104 S0
```

</details>

<details>
<summary>BEFORE LAYER CHANGE G-CODE</summary>

```
;BEFORE_LAYER_CHANGE
;[layer_z]
G92 E0
```


</details>

<details>
<summary>LAYER CHANGE G-CODE</summary>

```
{if timelapse_type == 1} ; timelapse with wipe tower
G92 E0
G1 E-[retraction_length] F1800
G2 Z{layer_z + 0.4} I0.86 J0.86 P1 F20000 ; spiral lift a little
G1 Y304 F20000
G1 X95 F20000
G92 E0
M400
TIMELAPSE_TAKE_FRAME
G1 Y324 F5000
G1 E[retraction_length] F300
G1 X65 F5000
G1 Y290 F20000
{elsif timelapse_type == 0} ; timelapse without wipe tower
TIMELAPSE_TAKE_FRAME
{endif}
G92 E0
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```
</details>
<details>
<summary>TIME LAPSE G-CODE</summary>

```
TIMELAPSE_TAKE_FRAME
```
</details>
<details>
<summary>CHANGE FILAMENT G-CODE</summary>

```
{ if current_extruder != next_extruder }
{if max_layer_z < 12}
G1 Z15 F1200
{else}
G1 Z{max_layer_z + 3.0} F1200
{endif}
TOOL_CHANGE_START F=[current_extruder] T=[next_extruder]
DISABLE_ALL_SENSOR
{if long_retractions_when_cut[previous_extruder]}
MOVE_TO_TRASH
G1 E-{retraction_distances_when_cut[previous_extruder]} F{old_filament_e_feedrate}
M400
{else}
G1 E-5 F{old_filament_e_feedrate}
{endif}
CUT_FILAMENT T=[current_extruder]
MOVE_TO_TRASH
M400
{if nozzle_temperature_range_high[current_extruder] >= nozzle_temperature_range_high[next_extruder]}
M104 S{nozzle_temperature_range_high[current_extruder]}
{else}
M104 S{nozzle_temperature_range_high[next_extruder]}
{endif}
M106 S0
M106 P2 S0
UNLOAD_T[current_extruder]
G92 E0
M83
G1 E2 F50
T[next_extruder]
{if nozzle_temperature_range_high[current_extruder] >= nozzle_temperature_range_high[next_extruder]}
SET_HEATER_TEMPERATURE HEATER=extruder TARGET={nozzle_temperature_range_high[current_extruder]} WAIT=1
{else}
SET_HEATER_TEMPERATURE HEATER=extruder TARGET={nozzle_temperature_range_high[next_extruder]} WAIT=1
{endif}
{if long_retractions_when_cut[previous_extruder]}
G1 E{retraction_distances_when_cut[previous_extruder]} F{old_filament_e_feedrate}
{endif}
M400
M106 S60
; FLUSH_START
G1 E1 F50
G1 E{65.5 * 0.58} F{old_filament_e_feedrate}
G1 E{65.5 * 0.02} F50
G1 E{65.5 * 0.18} F{old_filament_e_feedrate}
G1 E{65.5 * 0.02} F50
G1 E{65.5 * 0.18} F{old_filament_e_feedrate}
G1 E{65.5 * 0.02} F50
G1 E-[old_retract_length_toolchange] F1800
; FLUSH_END
{if flush_length_1 > 1}
M400
M106 S255
G91
G1 X-5 F60
G1 X5 F60
G90
CLEAR_FLUSH
M400
M106 S60
; FLUSH_START
G1 E[old_retract_length_toolchange] F300
G1 E{flush_length_1 * 0.58} F{new_filament_e_feedrate}
G1 E{flush_length_1 * 0.02} F50
G1 E{flush_length_1 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_1 * 0.02} F50
G1 E{flush_length_1 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_1 * 0.02} F50
G1 E-[old_retract_length_toolchange] F1800
; FLUSH_END
{endif}
{if flush_length_2 > 1}
M400
M106 S255
G91
G1 X-5 F60
G1 X5 F60
G90
CLEAR_FLUSH
M400
M106 S60
; FLUSH_START
G1 E[old_retract_length_toolchange] F300
G1 E{flush_length_2 * 0.58} F{new_filament_e_feedrate}
G1 E{flush_length_2 * 0.02} F50
G1 E{flush_length_2 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_2 * 0.02} F50
G1 E{flush_length_2 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_2 * 0.02} F50
G1 E-[new_retract_length_toolchange] F1800
; FLUSH_END
{endif}
{if flush_length_3 > 1}
M400
M106 S255
G91
G1 X-5 F60
G1 X5 F60
G90
CLEAR_FLUSH
M400
M106 S60
; FLUSH_START
G1 E[new_retract_length_toolchange] F300
G1 E{flush_length_3 * 0.58} F{new_filament_e_feedrate}
G1 E{flush_length_3 * 0.02} F50
G1 E{flush_length_3 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_3 * 0.02} F50
G1 E{flush_length_3 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_3 * 0.02} F50
G1 E-[new_retract_length_toolchange] F1800
; FLUSH_END
{endif}
{if flush_length_4 > 1}
M400
M106 S255
G91
G1 X-5 F60
G1 X5 F60
G90
CLEAR_FLUSH
M400
M106 S60
; FLUSH_START
G1 E[new_retract_length_toolchange] F300
G1 E{flush_length_4 * 0.58} F{new_filament_e_feedrate}
G1 E{flush_length_4 * 0.02} F50
G1 E{flush_length_4 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_4 * 0.02} F50
G1 E{flush_length_4 * 0.18} F{new_filament_e_feedrate}
G1 E{flush_length_4 * 0.02} F50
G1 E-[new_retract_length_toolchange] F1800
; FLUSH_END
{endif}
M104 S[new_filament_temp]
M400
M106 S255
G91
G1 X-5 F60
G1 X5 F60
G90
M109 S[new_filament_temp]
G92 E0
M400
CLEAR_FLUSH
CLEAR_OOZE
M400
M106 S0
TOOL_CHANGE_END
G1 Y305 F9000
ENABLE_ALL_SENSOR
{endif}
```
</details>

<details>
<summary>CHANGE EXTRUSION ROLE G-CODE</summary>

```

```
</details>
<details>
<summary>PAUSE G-CODE</summary>

```
M0
```
</details>
<details>
<summary>TEMPLATE CUSTOM G-CODE</summary>

```

```
</details>
</details>

***


## Weitere Hilfe

Unterstützung und Hilfe findest du in der [offiziellen Happy Hare Dokumentation](https://github.com/moggieuk/Happy-Hare/wiki)
***
> [!CAUTION]
> Nur für erfahrene Benutzer!!
