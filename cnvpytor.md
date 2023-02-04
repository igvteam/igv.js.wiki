# cnvpytor Track  

type = 'cnvpytor'



#### Options

[General options](Tracks-2.0#options-for-all-track-types)

Property  | Description | Default
------ | ------- | ------------
signal_name | Signal name <ul><li>rd_snp : Read depth and BAF Likelihood</li><li>rd : Read depth</li><li> snp : BAF likelihood</li></ul> | rd_snp
cnv_caller | Name of caller. Shows data based on available caller data. <br>Options<ul><li>MeanShift : Uses Read depth information</li><li>Combined : Uses both Read depth and BAF information</li></ul>  | Combined
bin_size | bin size. <ul> <li>pytor file: Bin size should be avialable in the pytor file</li><li>vcf: Bin size should be multiple of 10,000</li></ul> | 100000
colors | Color of the signals. Signal names are in order: <ul><li>Raw Read depth signal</li> <li>GC correct Read depth signal</li><li>CNV call signal</li><li>BAF 1</li><li>BAF 2</li></ul> | ['gray', 'black', 'green', 'blue', 'blue']

#### File formats
cnvpytor track can be loaded from either pytor or vcf files. 

#### pytor
[CNVpytor](https://github.com/abyzovlab/CNVpytor) produced file. 

#### vcf
VCF file with minimal information. Both  AD (for read depth information) and GT(Genotype information) fields are needed in the VCF file. The takes a while to load the track, as it process the entire vcf file.
#### Example

```javascript
{
    id: "pytor_track",
    type: "cnvpytor",
    name: "HepG2",
    url: "https://storage.googleapis.com/cnvpytor_data/HepG2_WGS.pytor",
}
```

#### example view

![](https://user-images.githubusercontent.com/21196859/216502565-0df04471-6e04-48e1-98a9-a8f8df287a27.png)



