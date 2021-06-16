igv.js supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html) for alignments in BAM format, and variants in VCF format (version 2.9).   Note CRAM is not currently supported for htsget.  To configure an alignment track for a htsget endpoint set sourceType to 'htsget', example:

```
{
  type: 'alignment',
  name: 'Alignments - NA12878',
  sourceType: 'htsget',
  format: 'bam',
  endpoint: 'https://htsget.ga4gh.org/reads/',
  id: 'giab.NA12878.NIST7086.1'
}
```

To configure a variant track (version 2.9)

```
{
  type: 'variant',
  name: 'Variants - NA12878',
  sourceType: 'htsget',
  format: "VCF",
  endpoint: 'https://htsget.ga4gh.org/variants/',
  id: 'giab.NA12878',
  height: 50
}
```