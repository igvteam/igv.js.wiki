#Data URIs

Track configuration fields for URLs (url, indexURL) can accept data URIs
containing the compressed modified-uuencoded contents of the corresponding file.

To create a dataURI for igv.js

Text formats

* Compress with gzip,   e.g.  ```gzip myAnnotations.bed```
* Modified uuencode the contents of the compressed file

After uuencoding  (javascript function ```btoa```) do the following character replacements

     enc.replace(/\+/g, '.').replace(/\//g, '_').replace(/=/g, '-');   // URL safe



For binary compressed formats the 

data:application/gzip;base64,H4sIAL2B61...