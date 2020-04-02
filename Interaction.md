# Interaction Track  (bedpe)

_**New in version 1.5.0**_

type = 'interaction'

#### Options

[General options](Tracks-2.0#options-for-all-track-types)

Property  | Description | Default
------ | ------- | ------------
arcOrientation | Direction of arcs (boolean, true ->up) | true
thickness | Line thickness | 2

#### File formats

##### [bedpe](https://bedtools.readthedocs.io/en/latest/content/general-usage.html)

#### Example

```javascript
{
   "url": "https://s3.amazonaws.com/igv.org.test/data/gm12878_loops.bedpe.gz",
   "type": "interaction",
   "format": "bedpe",
   "name": "GM12878 Loops (bedpe)"
}
```
