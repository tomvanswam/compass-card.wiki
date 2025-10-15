v1.0.0 has breaking changes, meaning the card wil not work as expected after updating.

### Semi-automatic update procedure

To upgrade your v0.x.x card, just open the card in the editor, and save it.
No changes needed to the card.
The configuration will update to the correct version, and your card is v1.0.0 ready.

If the compass-card is inside another card (horizontal/vertical-stack), use the visual editor menu to navigate to the compass-card. It will update to the new config.

### Manual update procedure

See following YAML examples of a full v0.x.x config and its v1.0.0 equivalent
_Note: the tap_action object does not change and you can keep the v0.x.x version._

v0.x.x

```yaml
type: custom:compass-card
name: title
entity: sensor.friends_direction
secondary_entity: sensor.friends_distance
direction_offset: 15
compass:
  language: pt
  indicator: arrow_outward
  show_north: true
```

v1.0.0 +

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
compass:
  north:
    show: true
    offset: 15
language: pt
```