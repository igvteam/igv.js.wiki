# WIG Track

type = 'wig'




#### Options

Property  | Description | Default
------ | ------- | ------------
autoscale | Autoscale track to maximum value in view |
autoscaleGroup | Identifier for an autoscale group.  Tracks with the same identifier are autoscaled together. |
min | Sets the minimum value for the data (y-axis) scale.  Usually zero.  | 0
max | Sets the  maximum value for the data (y-axis) scale. This value is ignored if autoscale = true | No default |
color | Track color. |"rgb(150,150,150)"
guideLines | Draws a horizontal line for each object in the given array: ```guideLines: [ {color: [color], y: [number], dotted: [bool]} ]```  Note: y value should be between min and max or it will not show.


*_Note:_  Color can be specified as a function.  The function will be
called with a track value, and should return a color string
as an "rgb(,,,)", hex string, or css color name.*

#### Example

```javascript
{
  type: "wig",
  name: "CTCF",
  url: "https://www.encodeproject.org/files/ENCFF356YES/@@download/ENCFF356YES.bigWig",
  min: "0",
  max: "30",
  color: "rgb(0, 0, 150)",
  guideLines: [
    {color: 'green', dotted: true, y: 25}, 
    {color: 'red', dotted: false, y: 5}
  ]
}

```

#### Object

```javascript
{
  chr: chr,
  start: integer,
  end: integer,
  value: float
}
```