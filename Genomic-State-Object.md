# **Developer Notes**


`igv.js` from version 1.1 supports multi-panel display. Here is a screenshot:

[[/img/igvjs-multi-panel.png|multi-panel]]


In support of multi-panel display the `browser` object creates a property that is a list of objects called `genomicState`. Below is a schematic layout of genomic state object corresponding to the above screenshot:

    browser.genomeStateList = 
    [

        // genomic state object for EGFR gene
        {
            // gene name
            locusSearchString: 'EGFR',

            // locus
            start: 55085723,
            end: 55276031,

            // igv.Chromosome
            chromosome:
                {
                    name: '7',
                    order: 6,
                    bpLength: 159138663
                },

            // igv.ReferenceFrame
            referenceFrame:
                {
                    chrName: '7',
                    start: 55085723,
                    bpPerPixel: 437.8251533742331
                },

            locusIndex: 0, // index in genome state object list
            locusCount: 3, // length of genome state object list

            selection:
                {
                    geneColors:
                        {
                            EGFR: 'rgb(228,26,28)'
                        },
                    gene: 'EGFR',
                    snp: null,
                    genesCount: 1
                }
        },

        // genomic state object for MYC gene
        {
            // gene name
            locusSearchString: 'MYC',

            // locus
            start: 128747313,
            end: 128754680,

            // igv.Chromosome
            chromosome:
                {
                    name: '8',
                    order: 7,
                    bpLength: 146364022
                },

            // igv.ReferenceFrame
            referenceFrame:
                {
                    chrName: '8',
                    start: 128747313,
                    bpPerPixel: 16.94861963190184
                },

            locusIndex: 1, // index in genome state object list
            locusCount: 3, // length of genome state object list

            selection:
                {
                    geneColors:
                        {
                            MYC: 'rgb(228,26,28)'
                        },
                    gene: 'MYC',
                    snp: null,
                    genesCount: 1
                }
        },

        // genomic state object for PTEN gene
        {
            // gene name
            locusSearchString: 'PTEN',

            // locus
            start: 89622193,
            end: 89729532,

            // igv.Chromosome
            chromosome:
                {
                    name: '10',
                    order: 9,
                    bpLength: 135534747
                },

            // igv.ReferenceFrame
            referenceFrame:
                {
                    chrName: '10',
                    start: 89622193,
                    bpPerPixel: 246.94555214723925
                },

            locusIndex: 2, // index in genome state object list
            locusCount: 3, // length of genome state object list

            selection:
                {
                    geneColors:
                        {
                            PTEN: 'rgb(228,26,28)'
                        },
                    gene: 'PTEN',
                    snp: null,
                    genesCount: 1
                }

        }
    ];
