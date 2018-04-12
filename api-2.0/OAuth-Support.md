# OAuth support

## **NOTE: igv.js beta only**

This section describes general OAuth support.  For Google applications see below.    Thanks to @vrockai for contributing this functionality.

Files provided behind an OAuth secured endpoint need a bearer access token to be accessed. The bearer access token can be provided within the track definition in several ways:
1. As a function returning the token string itself or a promise:
```js
{
  "name": "Phase 3 WGS variants",
  "format": "vcf",
  "url": "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz",
  "indexURL":  "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz.tbi",
  "type": "variant",
  "oauthToken": myOauthTokenFn
}
```
2. As a string:
```js
{
  "name": "Phase 3 WGS variants",
  "format": "vcf",
  "url": "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz",
  "indexURL":  "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz.tbi",
  "type": "variant",
  "oauthToken": "F0jh9korTyzd9kaZqZ0SzjKZuS3ut0i4P46Lc52m2JYHiLIcqzFAumpyxshU9mMQ13gJHtxD2fy"
}
```

If the token is provided it's sent in the "Authorization" header as a "Bearer" token for each request.

The function approach (1.) is preferred because it's a safe way how to provide up-to-date token to the igv.js browser all the time. The value approach (2.) will work only for a life of the token and the browser would need to be refreshed after the token is expired.

The function approach works out of the box with promises. The `myOauthTokenFn` could look like this:
```js
function myOauthTokenFn() {
  return $http.get(myOauthEndpointURL).then(parseAccessToken);      
}
```

Please be aware the token definition is shared between all the files within a single track. If the main files and index files are hosted in different locations, this approach may not work.

# Google Authentication

For Google resources  (google cloud storage, google drive, ga4gh, htsget on google servers) the oAuth access token can alternatively be set globally as shown below.  The token will be added as an Authorization header to all requests to google servers.

``` js
igv.setGoogleOauthToken(userAccessToken)
```