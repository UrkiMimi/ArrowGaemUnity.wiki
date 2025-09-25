# Map format overview
The mapping format is a heavily modified version of Beat Saber's V3 map format. Notes are stored in `colorNotes` with other key additions/edits being subject to edits/changes.

## Notes/Arrows [array] (colorNotes)
An arrow that is spawned in one of four lanes.

### Time [float] (b)
The specified time a note is spawned (in beats).
### Lane [int] (x)
Determines what lane the note should be in. Ranges from 0 to 3.

### Syntax
```json
{
  "colorNotes": 
  [
    {
       "b": 4, // Time
       "x": 2, // Lane
    }
  ]
}
```

## Animator Events [array] (cameraEvents)
An animated event that allows mappers to edit the playfield using basic transformation properties.

### Time [float] (b)
The specified time that an animation is played.

### Event Type [string] (t)
Type of animation that is used. This can be Position `pos`, Rotation `rot`, and Wave intensity `sin`

### Duration [float] (d)
Duration of an animation event

### Easing Type [string] (eType)
Type of easing to be used on an animation. Can be `out`, `in`, or `in out`. Defaults to linear if unspecified.

### Easing Curve [string] (eCurve)
Type of curve to be used on an easing. Below is the type of curves that can be used. Defaults to linear if unspecified.
- sine
- quad
- cubic
- quart
- quint
- expo
- circ
- back
- elastic

### Initial Tween [float[]] (init)
Initial values for a tween.

### Final Tween [float[]] (init)
Final values for a tween.

### Syntax
```json
{
  "b": 260, // Time
  "eType": "out", // Easing type
  "eCurve": "elastic", // Easing Curve
  "t": "sin", // Event Type
  "d": 2, // Duration
  "init": [2,0,0], // Initial tween
  "final": [0,0,0] // Final tween
},
```