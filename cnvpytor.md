# cnvpytor Track  

_**Available in igv.js release 2.15.0.**_

type = 'cnvpytor'

CNVpytor is tool for copy number analysis from read depth and B-allele frequency (BAF) of inherited variants. As input, it takes BAM and/or VCF files. The analyzed data is stored in pytor file and can be viewed using `cnvpytor` track in igv. One can also use a whole genome VCF file as an input to the `cnvpytor` track. In such a case  read depth and BAF information are calculated on-fly.

For details: https://github.com/abyzovlab/CNVpytor

#### Options

[General options](Tracks-2.0#options-for-all-track-types)

Property  | Description | Default
------ | ------- | ------------
signal_name | Available Signal names <ul><li>rd_snp : Read Depth and BAF Likelihood</li><li>rd : Read depth</li><li> snp : BAF likelihood</li></ul> | rd_snp
cnv_caller | Name of CNV caller <br>Options<ul><li> ReadDepth: Uses Read depth information only</li><li>2D: Uses both Read depth and BAF information</li></ul>  Shows data based on available caller data.| 2D
bin_size | Bin size <ul> <li>pytor file: Bin size should be avialable in the pytor file</li><li>vcf: Bin size should be multiple of 10,000</li></ul> | 100000
colors | Color of the signals. Signal details are in file format section. | ['gray', 'black', 'green', 'blue']

#### File formats
`cnvpytor` track can be loaded from either `pytor` or VCF files. 

- pytor
    *    [CNVpytor](https://github.com/abyzovlab/CNVpytor)-produced pytor file.
    *    Option to switch among available bin sizes.
    *    Option to switch among available CNV callers.
    *    Signals: <ul><li>Raw Read Depth</li> <li>GC Corrected Read depth</li><li>CNV call </li><li>Maximum of BAF likelihood</li></ul>

- vcf
    *    Whole genome VCF file with minimal information. Both  AD (Read Depth information) and GT (Genotype information) fields are needed in the VCF file. Loading the data may take time, as it reads the whole VCF file and calculates the signals.
    *    Currently only a single genotype field is supported.   Multi-sample VCFs are not supported.
    *    Currently, only ReadDepth CNV caller is available.
    *    Signals: <ul><li>Raw Read Depth</li> <li>Partition</li><li>CNV call </li><li>Maximum of BAF likelihood</li></ul>


#### Example



```javascript
{
    id: "pytor_track",
    type: "cnvpytor",
    name: "HepG2",
    url: "https://storage.googleapis.com/cnvpytor_data/HepG2_WGS.pytor",
}
```

#### Example View

![](https://user-images.githubusercontent.com/21196859/216502565-0df04471-6e04-48e1-98a9-a8f8df287a27.png)