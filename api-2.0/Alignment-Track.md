# Alignment Track

type = 'alignment'

### Options

Property  | Description | Default
------ | ------- | ------------
viewAsPairs | If true, paired reads are drawn as a single alignment.  | false
pairsSupported | If false, mate information in paired reads is ignored during downsampling and the 'View as Pairs' option is removed from the alignment track menu. | true
coverageColor | Color of coverage track | rgb(150, 150, 150)
color | Default color of alignment blocks | rgb(170, 170, 170)
deletionColor | Color of line representing a deletion | black
skippedColor | Color of line representing a skipped region (e.g. splice junction) | rgb(150, 170, 170)
insertionColor | Color of marker for insertions |  rgb(138, 94, 161)
negStrandColor | Color of alignment on negative strand.  Applicable if colorBy = "strand" | rgba(150, 150, 230, 0.75)
posStrandColor  | Color of alignment or position strand.  Applicable if colorBy = "strand" | rgba(230, 150, 150, 0.75)
pairConnectorColor | Color of connector line between read pairs ("view as pairs" mode).  Optional. | alignment color
colorBy | Alignment color option:  one of "none", "strand", "firstOfPairStrand", or "tag". Specify tag with colorByTag | "none"
colorByTag | Specific tag to color alignment by.  |
bamColorTag | Specifies a special tag that explicitly encodes an r,g,b color value.  Default value is "YC".  If "YC" does not encode an r,g,b color value set bamColorTag to null.  Must also set "colorBy" to "tag" to enable this option.  | "YC"
samplingWindowSize | Window (bucket) size for alignment downsampling in base pairs | 100
samplingDepth | Number of alignments to keep per bucket.  WARNING:  Setting this sampling depth to a high value will likely freeze the browser when viewing areas of deep coverage. | 100.
alignmentRowHeight | Height in pixels of an alignment row when in expanded mode | 14
readgroup | Readgroup ID value (tag 'RG').  |
sort | Initial sort option.  See table b. |
showSoftClips | Show soft-clipped regions | false
showMismatches | Highlight alignment bases which do not match the reference | true

#### Paired-end and mate-pair coloring options.

Property | Description | Default
-------- | ----------- | -------
pairOrientation | Expected orientation of pairs, one of ff, fr, or rf.  | Computed from data
minFragmentLength | Minimum expected fragment size.  Pairs below this size are optionally color-coded | Computed (fragment length - 3 * standard deviation)
maxFragmentLength | Maximum expected fragment size.   Pairs with fragment length > this value are optionally color-coded | Computed (mean fragment length + 3 * standard devation)


#### b) Sort option

Property | Description | Default
-------- | ----------- | -------
chr  | Sequence (chromosome) name  |
position    | Genomic position (integer) |
option   | Parameter to sort by.  One of 'BASE', 'STRAND', 'INSERT_SIZE', 'MATE_CHR', 'MQ', 'TAG' | 
tag      | Tag name to sort by.  Include only if option = 'TAG |   
direction | Sort directions.  ASC = ascending, DESC = descending | "ASC"

_Note: prior to release 2.7.0 position == locus, 'BASE' == 'NUCELOTIDE'_

#### Example - BAM file on Google Cloud Storage

```javascript
{
  type: "alignment",
  format: "bam",
  name: "NA12889",
  url: "gs://genomics-public-data/platinum-genomes/bam/NA12878_S1.bam",
  indexURL: "gs://genomics-public-data/platinum-genomes/bam/NA12878_S1.bam.bai",
  sort: {
    chr: "chr1",
    position: 155155358
    option": "BASE",
    direction: "ASC"
  }
}
```



#### Example - [htsget](http://samtools.github.io/hts-specs/htsget.html) resource.

igv.js versions > 2.8.6

```javascript
{
   type: 'alignment',
   sourceType: 'htsget',
   format: 'bam',
   url: 'https://htsget.ga4gh.org/reads/giab.NA12878.NIST7086.1',
   name: 'NA12878'
}
```

or

```javascript
{
   type: 'alignment',
   sourceType: 'htsget',
   format: 'bam',
   endpoint: 'https://htsget.ga4gh.org/reads/',
   datasetID: 'giab.NA12878.NIST7086.1',
   name: 'NA12878'
}


```



earlier versions



```javascript
{
   type: 'alignment',
   sourceType: 'htsget',
   url: 'http://35.196.212.220',
   endpoint: '/reads/',
   id: 'genomics-public-data/platinum-genomes/bam/NA12877_S1.bam',
   name: 'NA12878'
}
```