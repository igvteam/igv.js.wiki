In general servers hosting data for use by igv.js must support range headers and cross origin resource sharing (CORS).  


## Range requests

To host indexed files for use by igv.js (or IGV desktop) the server must support "Range" requests.  Many production servers support range headers by default.  Some servers, such as Flask,  require configuration settings to add support.  Some simple web servers, notably the built-in Jupyter server, do not support range headers at all.  Servers that do not support Range headers will not be able to host indexed files for use by igv.

Index files are optional for annotation formats, but mandatory for BAM and fasta files.   Bigwig and Bigbed files include an embedded index.  
 

## Cross Origin Resource Sharing (CORS)

Data served over http/https to igv.js , or any other javascript application, must include CORS headers unless the data is served from the same host as the page itself.    For a good introduction to CORS see [https://www.html5rocks.com/en/tutorials/cors/](https://www.html5rocks.com/en/tutorials/cors/).  Below are settings used for our test Apache server.  Note that these might not be appropriate for your production server.  These settings are configured in an ".htaccess" file, for details on setting response headers for your server see the server documentation.

    <IfModule mod_headers.c>
        Header set Access-Control-Allow-Origin "*"
        Header set Access-Control-Allow-Methods: "GET,POST,PUT,OPTIONS"
        Header set Access-Control-Allow-Headers: "RANGE, Cache-control, If-None-Match, Content-Type"
        Header set Access-Control-Expose-Headers: "Content-Length"
    </IfModule>

If serving data from an Amazon S3 bucket CORS headers can be figured as a property of the bucket.  Se Amazon documentation for details.  For our public test data the headers are configured as follows

    <?xml version="1.0" encoding="UTF-8"?>
    <CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <CORSRule>
            <AllowedOrigin>*</AllowedOrigin>
            <AllowedMethod>GET</AllowedMethod>
            <AllowedMethod>HEAD</AllowedMethod>
            <MaxAgeSeconds>3000</MaxAgeSeconds>
            <ExposeHeader>Content-Length</ExposeHeader>
            <ExposeHeader>Content-Type</ExposeHeader>
            <AllowedHeader>*</AllowedHeader>
         </CORSRule>
    </CORSConfiguration>


