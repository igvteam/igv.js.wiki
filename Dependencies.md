




## Version 1.09 ##

#### Google Fonts ####

igv.js is designed to work well with the following Google fonts: PT Sans and Open Sans.  Inclusion of these fonts
is recommended, but not required.
```JavaScript
<link rel="stylesheet" type="text/css" href='https://fonts.googleapis.com/css?family=PT+Sans:400,700'>
<link rel="stylesheet" type="text/css" href='https://fonts.googleapis.com/css?family=Open+Sans'>
```

#### jQuery UI CSS ####

A jQuery UI theme is required. The example below uses the "smoothness" theme.

```JavaScript
<link rel="stylesheet" type="text/css" href="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/themes/smoothness/jquery-ui.css"/>
```

#### Font Awesome CSS ####

Icons are implemented using [Font Awesome](https://fortawesome.github.io/Font-Awesome/).

```JavaScript
<link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">
```

#### IGV CSS ####

```JavaScript
<link rel="stylesheet" type="text/css" href="https://igv.org/web/release/1.0.1/igv-1.0.1.css">
```
#### jQuery JS ####

```JavaScript
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
```

#### jQuery UI JS ####

```JavaScript
<script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min.js"></script>
```


#### IGV JS ####

```JavaScript
<script src="https://igv.org/web/release/1.0.1/igv-1.0.1.js"></script>
```

#### Legacy Browser support ####

igv.js requires support for ECMAScript 6.  Most browsers support this, including current versions of Chrome, Firefox, and Safari, see https://kangax.github.io/compat-table/es6/.  To support older browsers or IE you will need to include shims for ECMA 6 and, depending on the target browser, ECMA 5.  

```JavaScript
<script src="https://cdnjs.cloudflare.com/ajax/libs/es5-shim/4.5.7/es5-shim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/es6-shim/0.35.3/es6-shim.js"></script>
```

### The complete package: copy and paste for version 1.09 ###

```JavaScript
<link rel="stylesheet" type="text/css" href="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/themes/smoothness/jquery-ui.css"/>
<link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">
<link rel="stylesheet" type="text/css" href="https://igv.org/web/release/1.0.1/igv-1.0.1.css">

<script src="https://cdnjs.cloudflare.com/ajax/libs/es5-shim/4.5.7/es5-shim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/es6-shim/0.35.3/es6-shim.js"></script>

<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min.js"></script>
<script src="https://igv.org/web/release/1.0.1/igv-1.0.1.js"></script>
```

## Beta (Version 1.1) ##


#### Font Awesome CSS ####

Icons are implemented using [Font Awesome](https://fortawesome.github.io/Font-Awesome/).

```JavaScript
<link rel="stylesheet" type="text/css" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">
```

#### IGV CSS ####

```JavaScript
<link rel="stylesheet" type="text/css" href="https://igv.org/web/release/1.0.1/igv-1.0.1.css">
```
#### IGV JS ####

```JavaScript
<script src="https://igv.org/web/release/1.0.1/igv-1.0.1.js"></script>
```
### The complete package: copy and paste for beta version / version 1.1 ###

```JavaScript

<link rel="stylesheet" type="text/css"  href="https://maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">

<link rel="stylesheet" type="text/css" href="https://igv.org/web/beta/igv.css">

<script src="https://cdnjs.cloudflare.com/ajax/libs/es5-shim/4.5.7/es5-shim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/es6-shim/0.35.3/es6-shim.js"></script>

<script type="text/javascript" src="https://igv.org/web/beta/igv-beta.min.js"></script>
```
