igv.js supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html) for alignments in BAM format.  
Note CRAM is not currently supported for htsget.  To configure an alignment track for a htsget endpoint:

```
{
   type: 'alignment',
   sourceType: 'htsget',
   url: 'http://35.196.212.220',
   endpoint: '/reads/',
   id: 'genomics-public-data/platinum-genomes/bam/NA12877_S1.bam',
   name: 'NA12878'
}
```