#Data URIs

Track configuration fields for URLs (url, indexURL) can accept data URIs
containing the compressed uuencoded contents of the corresponding file.

To create a dataURI for igv.js

Text formats

* Compress with gzip,   e.g.  ```gzip myAnnotations.bed```
* uuencode the contents of the compressed file

For binary compressed formats the 

data:application/gzip;base64,H4sIAL2B61...