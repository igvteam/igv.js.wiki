# Annotation Track

type = 'annotation'

#### File Formats

* bed
* gff3
* gtf
* genePred
* genePredExt
* peaks
* narrowPeak
* broadPeak
* bigBed
* bedpe

#### Configuration Options

Property  | Description | Default
------ | ------- | ------------
displayMode | Annotation display mode, one of "COLLAPSED", "EXPANDED", "SQUISHED" | "COLLAPSED"
expandedRowHeight | Height of each row of features in "EXPANDED" mode | 30
squishedRowHeight | Height of each row of features in "SQUISHED" mode | 15
nameField | For GFF/GTF file formats.  Name of column 9 property to be used for feature label | "Name"
maxRows | Maximum number of rows of features to display | 500
searchable | If true, feature names for this track can be searched for.  Use this option with caution, it is memory intensive.  This option should **will not work** with indexed tracks. | false
filterTypes | Array of gff feature types to filter from display. | ['chromosome, 'gene']
color | CSS color value for track features, e.g. "#ff0000" or "rgb(100,0,100)".  |  rgb(0,0,150)
altColor | If supplied, used for features on negative strand | 


#### colorBy option

The coloryBy property takes an object specifying the name of the field to color by, and look table of value to color string.  Fields are defined in GFF column 9.

```
{
  field: <property name>
  palette: {
       value1: "rgb(0,100,0)",
       value2: "rgb(100,0, 0",
       ...
  }
}
```

#### Example

```javascript

  {
    type: "annotation",
    format: "gtf",
    url: "https://s3.amazonaws.com/igv.broadinstitute.org/annotations/hg19/genes/gencode.v24lift37.annotation.sorted.gtf.gz",
    indexURL: "https://s3.amazonaws.com/igv.broadinstitute.org/annotations/hg19/genes/gencode.v24lift37.annotation.sorted.gtf.gz.tbi",
    displayMode: "SQUISHED",
    name: "Gencode v24 (gtf)",
    visibilityWindow: 10000000
  },

```




#### Feature



```javascript

{
  chr: chr,
  start: integer,
  end: integer,
  name: string
  score: float,
  strand: string,
  cdStart: integer,
  cdEnd: integer,
  color: string,
  exons: array
}

\\ Exon array
[
{
  start: integer,
  end: integer,
  cdStart: integer,
  cdEnd: integer,
  utr: boolean
}
]

```


Property | Description | Default
-------- | ----------- | -------
chr | Chromosome name.   **_Required_**
start | Start position,  0-based coordinates.   **_Required_** |
end | End position.  **_Required_** |
name | Dispaly name. |
score | Numerical score |
strand | Strand, one of  +, -, or .  |
cdStart | Left-most position of coding section, 0-based coordinates. |
cdEnd | Right-most position of coding section. |
color | CSS color string,  e.g.  "rgb(125, 100, 50)". |
exons | Array of exon objects. |
