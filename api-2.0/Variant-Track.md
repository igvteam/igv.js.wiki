# Variant Track

type = 'variant'

format = 'vcf'

#### Options

Property  | Description | Default
------ | ------- | ------------
sourceType | One of 'file', 'ga4gh'
displayMode | Display option.  'COLLAPSED' => show variants only,  'SQUISHED' and 'EXPANDED' => show calls. | 'EXPANDED'
homvarColor | CSS color used to represent homozygous non-reference calls.  | "rgb(17,248,254)"
hetvarColor | CSS color used to represent heterozygous calls. | "rgb(34,12,253)"
homrefColor | CSS color used to represent homozygous reference calls. | "rgb(200, 200, 200)"
squishedCallHeight | Height of genotype call rows in SQUISHED mode.  | 1
expandedCallHeight | Height of genotype call rows in EXPANDED mode | 10


#### Example


```javascript
{
  type: "variant",
  format: "vcf",
  url: "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.chr22.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz",
  indexURL: "https://s3.amazonaws.com/1000genomes/release/20130502/ALL.chr22.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz.tbi",
  name: "1KG variants (chr22)",
  squishedCallHeight: 1,
  expandedCallHeight: 4,
  displayMode: "squished",
  visibilityWindow: 1000
}

 ```


```