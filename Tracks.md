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

