igv.js 2.0 has no dependencies, simply include igv.js or igv.min.js.   For example

```html

<script type="text/javascript" src="https://igv.org/web/release/current/dist/igv.min.js"></script>

```

***

To load igv as a module using require.js

```javascript
requirejs(['igv'], function (igv) {
...
}
```
See https://igv.org/web/test/examples/igv-require.html for an example.

***

To load igv as an ES6 module

```javascript
import igv from 'igv.esm.js'
```
See https://igv.org/web/test/examples/igv-esm.html for an example.


