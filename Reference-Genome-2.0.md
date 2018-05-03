The reference genome must be defined by specifying either the _reference_ object or _genome_ identifier for hosted genomes. 

#### _reference_ object details
Option  | Description | Default
------ | ------- | ------------
id | UCSC or other id string.  Optional but recommended.
fastaURL | URL to a FASTA file. Required if id is not in the hosted genomes list below |
indexURL | URL to a FASTA index (.fai file).  Optional | \<fastaURL\>.fai
cytobandURL | URL to a cytoband ideogram file in UCSC format.  Optional  |
aliasURL | URL to a tab-delimited file defining aliases for chromosome names  (e.g. "1" <-> "chr1",  "MT" <-> "chrM", etc).  File should have 1 line per chromosome with all names for the chromosome listed, in arbitrary order.   Optional |
indexed | Flag indicating if the FASTA is indexed.  Optional | true
tracks | A list of tracks to be loaded with the genome.  See the [tracks](Tracks-2.0) description for details.  

#### _genome_ property

Genomes in the hosted list below can be specified with their identifier alone in the "genome" property.  For example
 
``` javascript
{
  ...
  genome: "hg19",
  ...
}
```

**Hosted genomes** 
* id = "hg38"
* id = "hg19"
* id = "hg18"
* id = "mm10"
