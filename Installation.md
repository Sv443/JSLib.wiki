### This article shows you how to install the script

Just include this tag in your HTML header and you are good to go:
```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/Sv443/jslib@1/jslib.js"></script>
```

Or install the script using npm (it is missing a few features though!):
```
> npm i svjsl --save
```

## Disabling the console watermark
If you don't want to have a watermark in your console or if there are multiple iframes on your page that use the JSLib (which will log multiple watermarks to the console), you can deactivate it by adding this attribute to the script tag:
```html
<script src="https://url.to/jslib.js" data-jsl_disablewatermark="true"></script>
```