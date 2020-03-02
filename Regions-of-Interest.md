# Regions of Interest

A Region of Interest (ROI) is a genomic region to be highlighted in all tracks or a specific track, typically by overlaying a transparent color.  An ROI set is configured as an "roi" property at either the root level (for all tracks), or on a specific track.  The value of an "roi" property is an annotation track configuration object. The following snippet from a browser configuration object creates a set of ROIs for all tracks, and a second set specific to a single track, from the feature intervals specified in ".bed" files:

```
roi: [
                {
                    name: 'ROI set 1',
                    url: 'https://s3.amazonaws.com/igv.org.test/data/roi/roi_bed_1.bed',
                    indexed: false,
                    color: "rgba(68, 134, 247, 0.25)"
                }
            ],
            tracks: [
                {
                    name: 'Some features',
                    url: 'https://s3.amazonaws.com/igv.org.test/data/roi/some_features.bed',
                    indexed: false,
                    roi: [{
                        name: 'ROI set 2',
                        url: 'https://s3.amazonaws.com/igv.org.test/data/roi/roi_bed_2.bed',
                        indexed: false,
                        color: "rgba(0, 150, 50, 0.25)"
                    }]
                }
            ]
```

An ROI can be loaded dynamically with the Browser loadROI function, for example

```
 browser.loadROI([
                        {
                            name: 'ROI set 1',
                            url: 'https://s3.amazonaws.com/igv.org.test/data/roi/roi_bed_1.bed',
                            indexed: false,
                            color: "rgba(68, 134, 247, 0.25)"
                        }
                  ]);

```

A ROI can be removed from the root browser object with the removeROI function, which takes the ROI name as an argument.  For example

```
browser.removeROI('ROI set 1');
```

Currently there is no API to dynamically add or remove a ROI from a specific track.
