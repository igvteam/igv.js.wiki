URL query parameters are supported if enabled in the browser configuration (supportQueryParameters == true).   In addition to the explict parameters below, any simple valued configuration option defined for the [Browser](Browser-Configuration-2.0) object may be specified via query parameter.   All query parameter values must be URI Encoded.

Parameter | Description
--------- | -----------
genome | reference genome id.  See list of hosted genomes above.
locus | initial locus
file | comma-delimited list of data file URLs.
sessionURL | URL to an IGV desktop session file.


Example
```
https://igv.org/app/?genome=hg19&locus=myc&file=https%3A%2F%2F1000genomes.s3.amazonaws.com%2Fphase3%2Fdata%2FHG01879%2Fexome_alignment%2FHG01879.mapped.ILLUMINA.bwa.ACB.exome.20120522.bam
```
