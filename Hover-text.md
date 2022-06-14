Customizing Hover Text

igv.js version 2.13.0 and later implements mouseover hover text for many feature track types.   This text can be customized as described below.  Note that hover text is used in the "title" HTML attribute, and must be a plain string.  HTML or other markup is not supported.

* Track configuration

    * ```hoverTextFields``` -- Array of string fields, which can be the name of a feature property ("hasOwnProperty"),  or attribute (e.g. from GFF column 9)

    * ```hoverText(feature)``` -- Function, takes a feature and returns hover text for that feature.   This will override (take precedence) over the track classe's ```hoverText``` function

* TrackBase subclasses

    * Implement the function ```hoverText(feature)``` -- return hover text for the provided feature. 



* ```hoverTextFields``` -- Array of string fields, which can be the name of a feature property ("hasOwnProperty"),  or attribute (e.g. from GFF column 9)

* ```hoverText(feature)``` -- Function, takes a feature and returns hover text for that feature.   This will override (take precedence) over the track's ```hoverText``` function



