The reference genome must be defined by specifying either the _reference_ object or _genome_ identifier for hosted genomes.

Notes:  
* IGV supports many references by ID,  see   for the current list.
* See the helper scripts [here](https://github.com/refinery-platform/get-reference-genomes) for preparing UCSC reference fasta.

### _reference_ object  (json)
#### example

```javascript
{
    "id": "hg38",
    "name": "Human (GRCh38/hg38)",
    "fastaURL": "https://s3.amazonaws.com/igv.broadinstitute.org/genomes/seq/hg38/hg38.fa",
    "indexURL": "https://s3.amazonaws.com/igv.broadinstitute.org/genomes/seq/hg38/hg38.fa.fai",
    "cytobandURL": "https://s3.amazonaws.com/igv.broadinstitute.org/annotations/hg38/cytoBandIdeo.txt",
    "tracks": [
      {
        "name": "Refseq Genes",
        "url": "https://s3.amazonaws.com/igv.org.genomes/hg38/refGene.txt.gz",
        "order": 1000000,
        "indexed": false
      }
    ]
  }
```

#### details

All properties except fastaURL are optional.   An index is highly recommended if the fasta is > a few mb in size.   Loading a large fasta file without an index is likely to freeze the browser.

Option  | Description | Default
------ | ------- | ------------
id | UCSC or other id string.  _Optional_ |
name | A descriptive name.  _Optional_ |
fastaURL | URL to a FASTA file. **Required**. |
indexURL | URL to a FASTA index (.fai file).  Optional | \<fastaURL\>.fai
cytobandURL | URL to a cytoband ideogram file in UCSC format.  _Optional_  |
aliasURL | URL to a tab-delimited file defining aliases for chromosome names  (e.g. "1" <-> "chr1",  "MT" <-> "chrM", etc).  File should have 1 line per chromosome with all names for the chromosome listed, in arbitrary order.   _Optional_ |
indexed | Flag indicating if the FASTA is indexed.  Ignored if indexURL is supplied.  The primary purpose of this property is to indicate that the fasta is not indexed.  _Optional_ |
tracks | A list of tracks to be loaded with the genome.  See the [tracks](Tracks-2.0) description for details.  _Optional_

### _genome_ property

Genomes in the hosted list below can be specified with their identifier alone in the "genome" property.  For example
 
``` javascript
{
  ...
  genome: "hg19",
  ...
}
```

**Hosted genomes** 
* id =  "hg38"
* id =  "hg19"
* id =  "hg18"
* id =  "mm10"
* id =  "gorGor4"
* id =  "panTro4"
* id =  "panPan2"
* id =  "susScr11"
* id =  "bosTau8"
* id =  "canFam3"
* id =  "rn6"
* id =  "danRer11"
* id =  "danRer10"
* id =  "dm6"
* id =  "ce11"
* id =  "sacCer3"

