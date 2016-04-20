## Browser Initialization ##

The igv.js browser is a JavaScript object designed to be embedded in web pages.  The object is created and initialized with the function

    igv.createBrowser(div, config)

The first argument is the parent div; the browser object is inserted into the DOM as a child of this object.
The second argument is an object defining configuration options.  The example below initializes igv with a single
annotation track:

        config = {
            showKaryo: false,
            showNavigation: true,
            reference: {
              id: "hg19",
              fastaURL: "//igv.broadinstitute.org/genomes/seq/hg19/hg19.fasta",
              cytobandURL: "//igv.broadinstitute.org/genomes/seq/hg19/cytoBand.txt"
            }
            tracks: [
                {
                    url: "//igv.broadinstitute.org/annotations/hg19/genes/gencode.v18.collapsed.bed",
                    label: "Genes",
                    order: 10000
                }
            ]
        };

        browser = igv.createBrowser(div, options);

The complete set of configuration options is documented [here](Browser).

Example web pages illustrating embedding are available [here](http://igv.org/web/examples).

After creation, client pages interact with the browser through the singleton _igv.browser_ object.  Typical interactions include creating of new tracks and navigation.  The browser API is documented [here](API).


## Dependencies ##


#### Google Fonts ####

igv.js is designed to work well with the following Google fonts: PT Sans and Open Sans.  Inclusion of these fonts
is recommended, but not required.

`<link rel="stylesheet" type="text/css" href='//fonts.googleapis.com/css?family=PT+Sans:400,700'>`
`<link rel="stylesheet" type="text/css" href='//fonts.googleapis.com/css?family=Open+Sans'>`

#### jQuery UI CSS ####

A jQuery UI theme is required. The example below uses the "smoothness" theme.

`<link rel="stylesheet" type="text/css" href="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/themes/smoothness/jquery-ui.css"/>`

#### Font Awesome CSS ####

Icons are implemented using Font Awesome.

 `<link rel="stylesheet" type="text/css" href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">`

#### IGV CSS ####

 `<link rel="stylesheet" type="text/css" href="//igv.org/web/beta/igv-beta.css">`


####jQuery JS####

`<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>`

####jQuery UI JS####

`<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min.js"></script>`


####IGV JS####

 `<script type="text/javascript" src="//igv.org/web/beta/igv-beta.js"></script>`


### The complete package: copy and paste ###

    <link rel="stylesheet" type="text/css" href="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/themes/smoothness/jquery-ui.css"/>
    <link rel="stylesheet" type="text/css" href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">
    <link rel="stylesheet" type="text/css" href="//igv.org/web/beta/igv-beta.css">
    <script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min.js"></script>
    <script type="text/javascript" src="//igv.org/web/beta/igv-beta.js"></script>
    