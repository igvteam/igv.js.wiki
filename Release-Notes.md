All releases can be found at **igv.org/web/release**

## 1.0.7
February 2017  
* Fixed bugs affecting large bam, tabix, and bigwig files. 

## 1.0.6
December 2016  
* Fixed bug causing IGV to freeze on small BAM files containing unmapped alignments. 

## 1.0.5
September 2016  
* Expand support for Google Cloud Storage urls (gs://) to all track types.
* Fixed bug preventing access to private Google Cloud Storage files. 

## 1.0.4
September 2016  
* Fixed error which could cause parsers for WIG and annotation formats to be applied incorrectly ([Issue #266](https://github.com/igvteam/igv.js/issues/266)). 

## 1.0.3
September 2016  
* Fixed problem affecting small (<65kb) tabix-indexed files.

## 1.0.2
September 2016  
  
Misc bug fixes and minor improvements:
* The *autoHeight* track property is now disabled if *height* is set. ([Issue #243](https://github.com/igvteam/igv.js/issues/243))
* Track *height* property is no longer ignored for WIG and BED tracks. ([Issue #243](https://github.com/igvteam/igv.js/issues/243))
* Account for coverage track height when displaying alignments. ([Issue #216](https://github.com/igvteam/igv.js/issues/216))
* Limit canvas height to max size of 32,000 pixels. ([Issue #234](https://github.com/igvteam/igv.js/issues/234)) 
* Set limit on alignment sampling depth to 2500
* Combining GFF features now enabled for indexed files. ([Issue #246](https://github.com/igvteam/igv.js/issues/246))
* Check file extension against known file types if format is not specified. ([Issue #239](https://github.com/igvteam/igv.js/issues/239)) 
* Enable toggling karyotype panel display. ([Issue #223](https://github.com/igvteam/igv.js/issues/223))
* Chromosome ideogram display is now optional. ([Issue #217](https://github.com/igvteam/igv.js/issues/217)) 
* Allow HTML in track labels. ([Issue #235](https://github.com/igvteam/igv.js/issues/235))
* Constrain view to minimum width of 40bp. ([Issue #180](https://github.com/igvteam/igv.js/issues/180))
* Loading some BAM files failed (specifically, BAM index files that used optional psuedo bin “37450”). ([Issue #242](https://github.com/igvteam/igv.js/issues/242))
* Displaying tabix indexed files failed for regions at the end of the file. ([Issue #254](https://github.com/igvteam/igv.js/issues/254))
* The track color picker was sometimes showing the wrong default color. ([Issue #253](https://github.com/igvteam/igv.js/issues/253))

## 1.0.1
June 2016
* Improved feature label placement on features partially out-of-view.  
* Deletions were not being rendered properly in GA4GH alignment tracks.
* GA4GH calls with authentication were failing with CORS errors.

## 1.0.0  
June 2016   
* Initial release