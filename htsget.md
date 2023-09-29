
igv.js supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html) for alignments in BAM format, and variants in VCF format (version 2.9).   Note CRAM and BCF formats are not currently supported for htsget.  To configure an alignment or variant track for a htsget server set sourceType to 'htsget'.  The 'format' property is required and must be either "vcf" for variants or "bam" for alignments.  "cram" and "bcf" are not supported.

NOTE: at the present time there are no public htsget servers available to test IGV code, and there is some variability in htsget implementations.   Issue reports for htsget will need to include some means for the igvteam to reproduce the error, which will usually mean an htsget server endpoint available to the team.

```
{
  format: 'bam',     // REQUIRED
  type: 'alignment',
  name: 'Alignments - NA12878',
  sourceType: 'htsget',
  url: 'https://<your htsget server>/reads/<dataset identifier>'
}
```

To configure a variant track (version 2.9)

```
{ 
  format: 'vcf',              // REQUIRED
  type: 'variant',         
  name: 'Variants - NA12878',
  sourceType: 'htsget',
  url: 'https://htsget.ga4gh.org/variants/giab.NA12878',
  height: 50
}
```