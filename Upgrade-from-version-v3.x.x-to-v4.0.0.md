# Manual update procedure

From v4.0.0 the visual editor covers every option. Options left at their default value are not written to the YAML. Check your configuration for the breaking changes below.

## A dynamic style of an indicator or value sensor follows that sensor

A `dynamic_style` without `sensor` on `indicator`, `state_value`, `state_units` or `state_abbreviation` of an indicator, or on `state_value` or `state_units` of a value sensor, used to follow the first value sensor (or the first indicator). It now follows its own sensor. To keep the old behaviour, set `sensor` (and `attribute`) in the dynamic style. See the `sensor:` line in the after example.

v3.x.x (the indicator color followed `sensor.wind_speed`, the first value sensor)

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.wind_direction
    indicator:
      image: arrow_inward
      dynamic_style:
        bands:
          - from_value: 10
            color: red
value_sensors:
  - sensor: sensor.wind_speed
```

v4.0.0 +

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.wind_direction
    indicator:
      image: arrow_inward
      dynamic_style:
        sensor: sensor.wind_speed
        bands:
          - from_value: 10
            color: red
value_sensors:
  - sensor: sensor.wind_speed
```

## `background_image` must be a URL

On the circle and in dynamic styles `background_image` has to be a full `http(s)://` URL or a path starting with `/` (like `/local/compass.png`), or empty, the same as an indicator `image`.

v3.x.x

```yaml
compass:
  circle:
    background_image: local/compass.png
```

v4.0.0 +

```yaml
compass:
  circle:
    background_image: /local/compass.png
```

## Relative image paths are rejected

An indicator `image` like `images/local/arrow.png` is no longer accepted.

v3.x.x

```yaml
indicator_sensors:
  - sensor: sensor.wind_direction
    indicator:
      image: images/local/arrow.png
```

v4.0.0 +

```yaml
indicator_sensors:
  - sensor: sensor.wind_direction
    indicator:
      image: /local/arrow.png
```

## 0 is a value

`0` for opacity, size, radius, line width, decimals and offsets is now used as `0` instead of falling back to the default. Remove these options (or set the value you want) where you used `0` to get the default.

## New options

Not breaking, but new in v4.0.0 (see [YAML configuration](https://github.com/tomvanswam/compass-card/wiki/1.-YAML-configuration)):

- `unknown_direction`: `north` (default), `last` or `hide`
- `tap_action` on each indicator and value sensor, and the actions `perform-action`, `toggle`, `assist` and `none`
- dynamic style `sensor` and `bands` are optional
- languages `sr` and `sr-Latn`

```yaml
type: custom:compass-card
unknown_direction: last
tap_action:
  action: navigate
  navigation_path: /dashboard-weather
indicator_sensors:
  - sensor: sensor.wind_direction
    tap_action:
      action: more-info
```
