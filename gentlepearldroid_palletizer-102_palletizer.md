# Model gentlepearldroid:palletizer-102:palletizer

Packs boxes from the pick-station onto the pallet in a
configurable pattern.

## Configuration

The following attribute template can be used to configure
this model:

```json
{
  "columns": <int>,
  "rows": <int>,
  "layers": <int>,
  "box_height_mm": <float>
}
```

### Attributes

The following attributes are available for this model:

| Name | Type | Inclusion | Description |
| ---- | ---- | --------- | ----------- |
| `columns` | int | Required | Boxes across the pallet |
| `rows` | int | Required | Boxes front to back |
| `layers` | int | Required | Layers to stack |
| `box_height_mm` | float | Required | Box height, in millimeters |

### Example Configuration

```json
{
  "columns": 2,
  "rows": 2,
  "layers": 2,
  "box_height_mm": 100
}
```

## DoCommand

If your model implements DoCommand, here is an example payload of each command that is supported:

### Example DoCommand

```json
{
  "command": "pack"
}
```

`pack` fills the pallet in the configured pattern and returns the count placed. `status` reports the palletizer state; `pick` and `place` run one box at a time.
