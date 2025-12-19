> [!IMPORTANT]
> Es wurde berichtet, dass der hier dokumentierte Ansatz nicht bei allen Maschinen zuverlässig funktioniert. Ich vermute, dass dies auf Unterschiede bei den verbauten induktiven Sensoren zurückzuführen ist. Wie unten erwähnt, waren die Abweichungen von Messung zu Messung in meinem Fall sehr gering, jedoch haben einige Nutzer auf Discord von deutlich größeren Abweichungen berichtet. Solltest du mit den folgenden Empfehlungen auf Probleme stoßen, kehre bitte zur ursprünglichen Standardkonfiguration zurück.

## Was geändert wurde und warum
Alle Änderungen erfolgen in der `printer.cfg`

### Änderungen der Z-Achse-Schrittmotoren
Finde die Abschnitte [stepper_z] und [stepper_z1] und setze microsteps auf 16.
```
step_pin:U_1:PB1
dir_pin:U_1:PB6
enable_pin:!U_1:PB0
microsteps: 16
rotation_distance: 4
full_steps_per_rotation: 200
endstop_pin:probe:z_virtual_endstop # U_1:PC3 for Z-max
endstop_pin_reverse:tmc2209_stepper_z:virtual_endstop
position_endstop:1
position_endstop_reverse:285
position_max:285
position_min: -4
homing_speed: 10
homing_speed_reverse: 10
second_homing_speed: 5
homing_retract_dist: 5.0
homing_positive_dir:false
homing_positive_dir_reverse:true
#step_pulse_duration:0.0000001

[stepper_z1]
step_pin:U_1:PC10
dir_pin:U_1:PA15
enable_pin:!U_1:PC11
microsteps: 16
rotation_distance: 4
full_steps_per_rotation: 200
endstop_pin_reverse:tmc2209_stepper_z1:virtual_endstop
#step_pulse_duration:0.0000001
```
> [!CAUTION]
> Ich persönlich konnte keine Verbesserung durch Verändern der `microsteps` feststellen!!

Finde außerdem die Abschnitte `[tmc2209 stepper_z]` und `[tmc2209 stepper_z1]` und stelle sicher, dass `interpolate` auf `False` gesetzt ist.
Das Setzen von `interpolate` auf `False` sorgt für eine genauere Bewegung der Z-Schrittmotoren.

```
[tmc2209 stepper_z]
uart_pin:U_1: PB7
run_current: 1.07
# hold_current: 0.17
interpolate: False
stealthchop_threshold: 99999
diag_pin:^U_1:PA13
driver_SGTHRS:100

[tmc2209 stepper_z1]
uart_pin:U_1: PC5
run_current: 1.07
# hold_current: 0.17
interpolate: False
stealthchop_threshold: 99999
diag_pin:^U_1:PC12
driver_SGTHRS:100
```

### Smart Effector
Der Abschnitt `Smart Effector` in der Konfiguration ist ein Qidi-spezifischer Ersatz für den traditionellen Klipper `Probe` Konfigurationsabschnitt, da er die Nutzung eines Sensors unter dem Druckbett für das Ermitteln des Düsen-Offsets mit einem Induktivsensor für das reguläre Bed-Meshing kombiniert.

Daher werden die meisten wesentlichen Änderungen für Z-Offset und Bed-Meshing in diesem Abschnitt am Plus4 vorgenommen.

Durch das Reduzieren der Geschwindigkeit in Kombination mit einer Verringerung der Mikroschritte in den Z-Stepper-Abschnitten ermöglichen wir es der `STM32-MCU` auf dem Plus4, die Klipper abfragt, den Auslösepunkt, an dem die Bauplatte erkannt wird, genauer zu erfassen.

Durch das Erhöhen von `sample_retract_dist` vergrößern wir den Abstand, den der Sensor zwischen mehreren Messungen anhebt. Dadurch kann der Sensor eine bessere Messung des tatsächlichen Auslösepunktes machen.

Hier setzen wir außerdem `samples` auf 1 (der Standardwert ist 2), da wir bereits die notwendigen Änderungen vorgenommen haben, um die Triggerpunkte des Bed-Meshings genauer zu erfassen. Bei einer Wieerholung von 1 haben die Felder `samples_tolerance` und `sample_tolerance_retries` praktisch keine Wirkung. Wenn du `samples` bei 2 belassen oder sogar auf 3 erhöhen möchtest, kannst du die Wiederholgenauigkeit der Messpunkte in Aktion beobachten.

Suche den Abschnitt `[smart_effector]` und ändere die Felder `speed`, `samples` und `sample_retract_dist`. Setze außerdem `samples_tolerance` auf `0,013`, wenn du planst, mehr als 1 Wiederholung pro Punkt zu verwenden
```
[smart_effector]
pin:U_1:PC1
recovery_time:0
x_offset: 25
y_offset: 1.3
z_offset: 0.000001
speed:2.5
lift_speed:5
probe_accel:50
samples: 1
samples_result: submaxmin
sample_retract_dist: 10
samples_tolerance: 0.013
samples_tolerance_retries:5
```
### Bed Mesh

Aufgrund der großen Bauplatte des Plus4 bevorzuge ich persönlich mehr Messpunkte, daher habe ich `probe_count` von `9,9` auf `11,11` erhöht und die `bicubic_tension` von `0,4` auf `0,3` reduziert, da wir nun mehr Messpunkte berücksichtigen müssen.

Selbst wenn du sonst nichts in diesem Abschnitt änderst, solltest du mindestens `horizontal_move_z` auf `10` setzen, um sicherzustellen, dass sich der Sensor vor jeder Messung ausreichend von der Bauplatte entfernt befindet.

Suche den Abschnitt `[bed_mesh]` und ändere ihn wie folgt:
```
[bed_mesh]
speed:150
horizontal_move_z:10
mesh_min:25,10
mesh_max:295,295
probe_count:11,11
algorithm:bicubic
bicubic_tension:0.3
mesh_pps: 2,2
```
### Z-Tilt
Normalerweise wird die Konfiguration des Z-Tilt-Mechanismus nur einmal über den UI-Bildschirm des Druckers beim manuellen Nivellieren des Betts durchgeführt.

Das Erhöhen der `horizontal_move_z`-Distanz im `Z-Tilt`-Abschnitt ermöglicht es der induktiven Sonde, sich vollständig von der Bauplatte zu entfernen, wodurch die Genauigkeit der Messpunkte verbessert wird.

Suche den Abschnitt `[z_tilt]` und ändere die Felder `horizontal_move_z`, retries und `retry_tolerance` wie folgt:
```
[z_tilt]
z_positions:
    -17.5,138.5
    335.7,138.5

points:
    0,138.5
    255,138.5

speed: 150
horizontal_move_z: 10
retries: 5
retry_tolerance: 0.013
```
