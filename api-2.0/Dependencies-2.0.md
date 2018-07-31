igv.js 2.0 has no dependencies, simply include igv.min.js

```html

<script type="text/javascript" src="https://igv.org/web/release/2.0.0-beta3/dist/igv.min.js"></script>

```

To load igv as an AMD module using require.js

```javascript
requirejs(['igv'], function (igv) {
...
}
```
See http://igv.org/web/test/examples/igv-require.html for an example using this approach.



