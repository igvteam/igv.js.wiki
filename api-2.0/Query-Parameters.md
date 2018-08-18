URL query parameters are supported if enabled in the browser configuration (supportQueryParameters == true).   In addition to the explict parameters below, any simple valued configuration option defined for the [Browser](Browser-Configuration-2.0) object may be specified via query parameter.   All query parameter values must be URI Encoded.

Parameter | Description
--------- | -----------
genome | reference genome id.  See list of hosted genomes above.
file | comma-delimited list of data file URLs.
sessionURL | URL to an IGV desktop session file.


Example
```
https://igv.org/web/test/examples/igvjs.html?genome=hg19&locus=myc&file=https%3A%2F%2Fdata.broadinstitute.org%2Figvdata%2F1KG%2Fb37%2Fdata%2FHG02450%2Falignment%2FHG02450.mapped.ILLUMINA.bwa.ACB.low_coverage.20120522.bam%2Chttps%3A%2F%2Fs3.amazonaws.com%2Figv.broadinstitute.org%2Fannotations%2Fhg19%2Fgenes%2Fgencode.v18.collapsed.bed
```
