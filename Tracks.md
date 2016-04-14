Tracks in igv.js are categorized by type.  Each type is designed to display a particular class of genomic data, such as read alignments or annotations.   Current types include

* annotation -- for displaying non-quantitative genome annotations such as genes.  This is the most generic track type.  Associated with bed and gff files.
* wig -- for displaying quantitative genomic data, such as ChIP peaks and alignment coverage.  Associated with wig, bedgraph, and bigwig files.
* alignment -- for displaying read alignments.  Associated with bam files
* variant -- for displaying genome variants.  Associated with vcf files.
* seg -- for displaying segmented copy number data.  Associated with seg files.

Configuring Tracks

Tracks can be added during initial browser configuration, or via the browser api with the loadTrack function.  In both cases a track is configured with a json-like object.  For example,  the following object creates a gene annotation track from an indexed bed file.  The track will open initially in "expanded" mode.

    {
      name: "Genes",
      type: "annotation",
      format: "bed",
      sourceType: "file",
      url: "//igv.broadinstitute.org/annotations/hg19/genes/gencode.v18.collapsed.bed",
      indexURL: "//igv.broadinstitute.org/annotations/hg19/genes/gencode.v18.collapsed.bed.idx",
      displayMode: "EXPANDED"
    }





