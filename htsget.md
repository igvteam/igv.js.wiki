igv.js beta supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html).  To configure an alignment track for a htsget endpoint:

```
{
  type: 'alignment',
  sourceType: 'htsget',
  endpoint: 'http://htsnexus.rnd.dnanex.us/v1',
  id: 'BroadHiSeqX_b37/NA12878',
  name: 'NA12878'
}
```