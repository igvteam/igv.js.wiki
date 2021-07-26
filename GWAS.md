# GWAS Track

_**New in version 1.5.0**_

type = 'gwas'

#### Options

Property  | Description | Default
------ | ------- | ------------
min | Sets the minimum value for the data (y-axis) scale.    | 0
max | Sets the  maximum value for the data (y-axis) scale.  | 25 for p-value (-log10(pvalue)),  1 for posterior probability |
format | File format, either "bed" or "gwas" | 
posteriorProbability | If true values are interpreted as probabilities with a range 0-1.  By default values are treated as p-values and plotted as -log10(P-value). | false
dotSize | Diameter of dots in pixels | 3
columns | For ```gwas``` format only.  Declaration of column number for chromosome, position, and value. Optional, if specified all must be provided.  See example below. | |


#### File formats

GWAS tracks can be loaded from either bed or gwas files. 

##### bed

5 columns (chromosome, start, end, name, value).  Additional columns are ignored.  Note bed format uses UCSC "0-based" positions, so the first position in the chromosome has start=0, end=1.

##### gwas

This is a flexible tab-delimited format.  Any number of columns are supported but must include chromosome, position (1- based), and value (p-value or probability).  A column header is required.  Position of the required columns can be specified in the file column header, as described [here](https://software.broadinstitute.org/software/igv/GWAS), or in the track configuration (see above and example).   Remaining columns are used for the popup text display.


#### Example

```javascript
{
   type: "gwas",
   format: "gwas",
   name: "GWAS sample",
   url: "https://www.dropbox.com/s/7ex70zwt1o4n8d8/gwas_sample.tsv.gz?dl=0",
   indexed: false,
   columns: {
      chromosome: 12,
      position: 13,
      value: 28
   }
}
```
