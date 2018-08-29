
browser.on(eventType, handler)

browser.off(eventType, handler)

trackremoved - array of tracks removed
trackdrag
trackdragend
locuschange - referenceFrame, locusString
trackclick - popupDataArray


Examples

```
browser.on('locuschange', function (referenceFrame, label) {
                        window.location.replace(HASH_PREFIX + label);
                    });
```

```
browser.on('trackclick', function (track, popoverData) {

})
```

```
browser.on('trackclick', function (track, popoverData) {


```