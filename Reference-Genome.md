The reference genome must be defined by specifying either the _reference_ object or _genome_ identifier for hosted genomes.

Notes:  
* IGV supports a number of references by ID,  see [genomes.json](https://s3.amazonaws.com/igv.org.genomes/genomes.json)
 for the current list.  To use these specify ```genome: <id>``` as noted below, a ```reference``` object is not required.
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
indexURL | URL to a FASTA index (.fai file).  An index file is optional, but if not supplied the entire fasta is read. | 
cytobandURL | URL to a cytoband ideogram file in UCSC format.  _Optional_  |
aliasURL | URL to a tab-delimited file defining aliases for chromosome names  (e.g. "1" <-> "chr1",  "MT" <-> "chrM", etc).  File should have 1 line per chromosome with all names for the chromosome listed, in arbitrary order.   _Optional_ |
indexed | Flag indicating if the FASTA is indexed.  Ignored if indexURL is supplied.  The primary purpose of this property is to indicate that the fasta is not indexed.  _Optional_ |
tracks | A list of tracks to be loaded with the genome.  See the [tracks](Tracks-2.0) description for details.  _Optional_
chromosomeOrder | **Release 2.2** An array of chromosome names defining the order in the whole genome view and chromosome pulldown selector, if used.   _Optional_
headers | http headers to include with each request. For example {"authorization": "bearer: token"}.  _Optional_ |
wholeGenomeView | Construct a "whole genome" view from the individual sequences.  This is useful for finished assemblies with a few (< 50) large chromosomes.  Its not useful for assemblies with a single or conversely thousands of sequences. _Optional_ |  true

### _genome_ property

Genomes in the hosted list below can be specified by identifier with the genome property, in lieu of a reference object.  For example
 
``` javascript
{
  ...
  genome: "hg19",
  ...
}
```

**Hosted genomes** 

The current list of pre-defined reference genomes is available [here](https://s3.amazonaws.com/igv.org.genomes/genomes.json)

