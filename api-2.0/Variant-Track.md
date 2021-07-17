# Variant Track

The variant track displays variant records from "VCF" files or equivalents. 


#### Options

Property  | Description | Default
------ | ------- | ------------
displayMode | Display option.  'COLLAPSED' => show variants only,  'SQUISHED' and 'EXPANDED' => show calls. | 'EXPANDED'
squishedCallHeight | Height of genotype call rows in SQUISHED mode.  | 1
expandedCallHeight | Height of genotype call rows in EXPANDED mode | 10

#### Variant color options. (igv.js version 2.9.2)

Property  | Description | Default
------ | ------- | ------------
color | Specify a variant color, or function that takes a variant object and returns a color. |
variantColorBy | Specify an INFO field to color variants by.  Optional, if specified takes precedence over ```color``` property |
variantColorTable | Color table mapping INFO field values to colors.  Use in conjunction with variantColorBy.  Optional, if not specified a color table will be generated. |

#### Genotype color options
Property  | Description | Default
------ | ------- | ------------
noCallColor | Color for no-calls | "rgb(250, 250, 250)"
homvarColor | CSS color for homozygous non-reference calls.  | "rgb(17,248,254)"
hetvarColor | CSS color for heterozygous calls. | "rgb(34,12,253)"
homrefColor | CSS color for homozygous reference calls. | "rgb(200, 200, 200)"


#### Tabix indexed file example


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

#### htsget example (version 2.9.0)


```javascript
{
  type: 'variant',
  name: 'Variants - NA12878',
  sourceType: 'htsget',
  format: "VCF",
  url: 'https://htsget.ga4gh.org/variants/giab.NA12878',
  height: 50
}
```