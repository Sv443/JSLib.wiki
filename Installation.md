Just include this tag in your HTML header and you are good to go:
```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/Sv443/jslib@1/jslib.js"></script>
```

To install the npm version which offers many different features, please [click here](https://github.com/Sv443/JSLib-npm)

### Disabling the console watermark
If you don't want to have a watermark in your console or if there are multiple iframes on your page that use JSLib (which will log multiple watermarks to the console), you can deactivate it by modifying the script tag like this:
```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/Sv443/jslib@1/jslib.js" data-jsl_disablewatermark="true"></script>
```

In order to disable it in npm, you just have to add the `data-jsl_disablewatermark="true"` attribute to any script tag and you can even make an empty script tag.