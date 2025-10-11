### Manual update procedure

The `indicator_sensor[x].indicator.type` parameter has been renamed to `indicator_sensor[x].indicator.image`. See the 8th line in the following before and after examples. 

v2.0.0 +

```yaml
type: custom:compass-card
header:
  title:
    value: title
indicator_sensors:
  - sensor: sensor.friends_direction
    indicator:
      type: arrow_outward
value_sensors:
  - sensor: sensor.friends_distance
```

v3.0.0 +

```yaml
type: custom:compass-card
header:
  title:
    value: title
indicator_sensors:
  - sensor: sensor.friends_direction
    indicator:
      image: arrow_outward
value_sensors:
  - sensor: sensor.friends_distance
```