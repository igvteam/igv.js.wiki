The reference genome must be defined by specifying either the _reference_ object or _genome_ identifier for hosted genomes.  These are mutually exclusive options, do not specify both.

### _genome_ property

igv.js supports a number of genome references,  see [genomes.json](https://s3.amazonaws.com/igv.org.genomes/genomes.json)
for the current list. 
 
``` javascript
{
  ...
  genome: "hg38",
  ...
}
```


### _reference_ object 

To define or customize a reference genome the reference property can be used.  

#### example

```javascript

{
  ...

  reference: {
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
  ...

}
```

#### details

All properties except fastaURL are optional.   An index is highly recommended if the fasta is > a few mb in size.   Loading a large fasta file without an index is likely to freeze the browser.

Option  | Description | Default
------ | ------- | ------------
id | UCSC or other id string.  _Optional_ |
name | A descriptive name.  _Optional_ |
fastaURL | URL to a FASTA file. **Either fastaURL or twoBitURL is required**. |
indexURL | URL to a FASTA index (.fai file).  An index file is optional, but if not supplied the entire fasta is read. | 
twoBitURL | URL to a UCSC two-bit sequence file (Version 3.0).  Required if fastaURL is not defined.  If both fastaURL and twoBitURL are defined twoBitURL will be used for igv.js version >= 3.0, fastaURL for earlier igv.js versions.
cytobandURL | URL to a cytoband ideogram file in UCSC format.  _Optional_  |
aliasURL | URL to a tab-delimited file defining aliases for chromosome names.  File should have 1 line per chromosome with all names for the chromosome, separated by tabs, in arbitrary order.  See the example below.   _Optional_ |
chromSizesURL | URL to a UCSC .chrom.sizes file.   This can be used in combination with twoBitURL to support the whole genome view.  |
indexed | Flag indicating if the FASTA is indexed.  Ignored if indexURL is supplied.  The primary purpose of this property is to indicate that the fasta is not indexed.  _**Deprecated as of Version 3.0**_ |
tracks | A list of tracks to be loaded with the genome.  See the [tracks](Tracks-2.0) description for details.  _Optional_
chromosomeOrder | **Release 2.2** An array of chromosome names defining the order in the whole genome view and chromosome pulldown selector, if used.   _Optional_
headers | http headers to include with each request. For example {"authorization": "bearer: token"}.  _Optional_ |
wholeGenomeView | Construct a "whole genome" view from the individual sequences.  This is useful for finished assemblies with a few (< 50) large chromosomes.  Its not useful for assemblies with a single or conversely thousands of sequences. _Optional_ |  true


#### Chromosome alias example

Below is the contents of a chromosome alias file.

```
chr1	1	CM000663.2	NC_000001.11
chr2	2	CM000664.2	NC_000002.12
chr3	3	CM000665.2	NC_000003.12
chr4	4	CM000666.2	NC_000004.12
chr5	5	CM000667.2	NC_000005.10
chr6	6	CM000668.2	NC_000006.12
chr7	7	CM000669.2	NC_000007.14
chr8	8	CM000670.2	NC_000008.11
chr9	9	CM000671.2	NC_000009.12
chr10	10	CM000672.2	NC_000010.11
chr11	11	CM000673.2	NC_000011.10
chr12	12	CM000674.2	NC_000012.12
chr13	13	CM000675.2	NC_000013.11
chr14	14	CM000676.2	NC_000014.9
chr15	15	CM000677.2	NC_000015.10
chr16	16	CM000678.2	NC_000016.10
chr17	17	CM000679.2	NC_000017.11
chr18	18	CM000680.2	NC_000018.10
chr19	19	CM000681.2	NC_000019.10
chr20	20	CM000682.2	NC_000020.11
chr21	21	CM000683.2	NC_000021.9
chr22	22	CM000684.2	NC_000022.11
chrX	X	CM000685.2	NC_000023.11	23
chrY	Y	CM000686.2	NC_000024.10	24
chrM	MT	J01415.2	NC_012920.1	chrMT
```



