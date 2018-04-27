
**igv.js** is an embeddable interactive genome visualization component written in JavaScript and CSS. 
It is based on the desktop [Integrative Genomics Viewer (IGV)](www.broadinstitute.org/igv), and developed by the same team.

#### Quick links for developers
* [Creating the embeddable IGV browser object.](Browser-Configuration-1.0)
* [Controlling the browser object.](Browser-Control-1.0)
* [Track types and configuration options.](Tracks-1.0)
* [Dependencies.](Dependencies)

See [here](http://igv.org/web/examples) for **examples** that illustrate embedding igv.js in web pages.

**Releases**

* *Current Release:*
https://igv.org/web/release/1.0.9 

* *Current Beta Release (built periodically with next release features):*
https://igv.org/web/release/2.0.0-beta3

* *Nightly Build (caution advised):* 
https://igv.org/web/test/dist

**Building from Source**
To build the distribution files run "grunt" from the repository root directory.  This will create a "dist" directory with igv.js, igv.min.js, and igv-all.css.  See the examples folder for pages that use the resulting "dist" directory. 

See https://gruntjs.com/  for information for installing grunt. 
  
See also the [Release Notes](https://github.com/igvteam/igv.js/wiki/Release-Notes)