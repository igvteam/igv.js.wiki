## NOTE:

**The information below is for historical purposes.   The public endpoints used to test htsget have fallen out of maintenance and no longer work.  Without a test server known to be correct its not possible for us to support htsget.   The code has not been removed, and it may or may not work, but it is no longer supported.**




igv.js supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html) for alignments in BAM format, and variants in VCF format (version 2.9).   Note CRAM and BCF formats are not currently supported for htsget.  To configure an alignment or variant track for a htsget server set sourceType to 'htsget', an

```
{
  type: 'alignment',
  name: 'Alignments - NA12878',
  sourceType: 'htsget',
  format: 'bam',
  url: 'https://htsget.ga4gh.org/reads/giab.NA12878.NIST7086.1'
}
```

To configure a variant track (version 2.9)

```
{
  type: 'variant',
  name: 'Variants - NA12878',
  sourceType: 'htsget',
  format: 'vcf,
  url: 'https://htsget.ga4gh.org/variants/giab.NA12878',
  height: 50
}
```