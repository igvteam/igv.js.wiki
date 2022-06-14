**Note:  development notes, not official documentation.  **



track._hoverText(clickState) - returns a plain, non-formatted string for hover popup text for a track.


Customization

TrackBase subclasses

* Implement hoverText(feature) -- return hover text for the provided feature

Track configuration

* ```hoverTextFields``` -- Array of string fields, which can be the name of a feature property ("hasOwnProperty"),  or attribute (e.g. from GFF column 9)

* ```hoverText(feature)``` -- Function, takes a feature and returns hover text for that feature.   This will override (take precedence) over the track's ```hoverText``` function



User override --  hoverText(feature)
