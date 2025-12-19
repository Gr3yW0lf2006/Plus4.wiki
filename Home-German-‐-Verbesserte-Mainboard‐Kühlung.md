# Kühlungskonfiguration

Standardmäßig ist der Kühlventilator der Hauptplatine nur aktiv bzw. eingeschaltet, wenn die X-/Y-Schrittmotoren aktiv sind (also während des Druckens). Während dies dafür sorgt, dass der Drucker in Leerlaufzeiten ohne Druckbetrieb leiser ist, kann es dazu führen, dass die Haupt-CPU und verschiedene Komponenten auf der Hauptplatine sehr warm werden.

Die folgende Konfigurationsänderung verändert dieses Verhalten. Stattdessen ist der Kühlventilator der Hauptplatine immer aktiv, jedoch mit sehr niedriger Drehzahl im Leerlauf, um sicherzustellen, dass sich Hauptplatine und CPU nicht übermäßig aufheizen. Steigt die CPU-Temperatur über einen festgelegten Wert (45 °C), wird die Drehzahl des Hauptplatinenlüfters erhöht, um die Temperaturen möglichst stabil zu halten.

## Bearbeiten der printer.cfg

Um deine Datei `printer.cfg` zu bearbeiten, geschieht dies in der Regel über die Weboberfläche des Druckers im Reiter `Konfiguration`. Suche dort die Datei `printer.cfg` und klicke sie an.

Wenn du mit dem Bearbeiten fertig bist, drücke in der WeboberflächeI auf `SAVE & RESTART`.
<br/>
## Änderungen
Als erstes suche und finde den Abschnitt `[controller_fan board_fan]`und kommentiere ihn einfach aus
```
# [controller_fan board_fan]
# pin:U_1:PC4
# max_power:1.0
# shutdown_speed:1.0
# cycle_time:0.01
# fan_speed: 1.0
# heater:chamber
# stepper:stepper_x,stepper_y
```
> [!TIP]
> Abhängig von der Firmware-Version kann der Abschnitt `[controller_fan board_fan]` kürzer oder länger sein!

Jetzt fügst du unter dem auskommentierten Abschnitt folgendes ein:
```
[temperature_fan board_fan]
pin:U_1:PC4
max_power: 1.0
shutdown_speed: 1.0
cycle_time: 0.01
off_below: 0
sensor_type: temperature_host
control: pid
pid_deriv_time: 2.0
pid_Kp: 5
pid_Ki: 2
pid_Kd: 5
target_temp: 50
min_speed: 0.3
max_speed: 1.0
min_temp: 0
max_temp: 100
```
Bei `target_temp: 50` kann auch ein für dich besser passender Wert eingesetzt werden, zum Beispiel `target_temp: 40`