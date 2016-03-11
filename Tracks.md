The igv genome browser is a container for a list of Tracks.  

Tracks are typed.  Each track type supports visualization of a class of annotation or data features with common properties and methods required by the track.

Feature types

Alignment
Annotation
Segmented copy number
Wig data
Eqtl
Gwas

Sources

Files
  predefined format
  custom format
Webservices
  predefined
  custom


Source attributes

type   -- file, enumerated webservice, custom webservice     
protocol  ??   local, http, gcs   or is just local, url enough?
format
url
indexURL
headURL | headPATH
withCredentials
headers
tokens
localFile
indexed
visibilityWindow   ?  <= try to make property of track

ga4gh
 datasetId
 readGroupSetIds
 authKey
 variantSetId
 callSetIds

bam
  samplingWindowSize
  samplingDepth
  sortOption ???   (source or track property?)
  filterOption ???   

encode
 filePath

biquery
  cohort

immvar
  cellConditionId
  valueThreshold


gwas
  proxy XXXX get ride of this
  variantURL
  traitURL

t2dVariantSource
  trait
  dataset
  pvalue
  valueThreshold
  queryJson
  jsonToVariants
  









