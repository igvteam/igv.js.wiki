# Query Parameters

URL query parameters are supported if enabled in teh browser configuration (supportQueryParameters == true).   In addition to the explict parameters below, any simple valued configuration option may be specified via query parameter.

Parameter | Description
--------- | -----------
genome | reference genome id.  See list of hosted genomes above.
file | comma-delimited list of data file URLs.
sessionURL | URL to an IGV desktop session file.


Example
``` html
https://igv.org/web/test/examples/igvjs.html?genome=hg19&locus=myc&file=https%3A%2F%2Fdata.broadinstitute.org%2Figvdata%2F1KG%2Fb37%2Fdata%2FHG02450%2Falignment%2FHG02450.mapped.ILLUMINA.bwa.ACB.low_coverage.20120522.bam
```
