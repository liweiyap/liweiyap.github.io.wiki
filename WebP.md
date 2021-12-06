# Converter for WebP image format

https://www.freeconvert.com/png-to-webp/download

❤️

# WebP fallback to PNG or JPEG

WebP is supported on Safari only from [Safari 14](https://caniuse.com/?search=webp) onwards.
* This is not so much of a problem on iOS, because iOS 14 is available on iPhone 6S (2015) and newer devices.
* However, on Mac OS, you have to be running not only Safari 14 but also Big Sur, which is officially supported on devices made from [2013 onwards](https://en.wikipedia.org/wiki/MacBook_Pro#Supported_macOS_releases), or unofficially supported on devices made from early 2008 onwards via a [patch](https://dortania.github.io/OpenCore-Legacy-Patcher/MODELS.html#macbook-pro). Macs might not be recycled as regularly as iPhones.

Thus, we use a trick detailed [here](https://usefulangle.com/post/114/webp-image-in-html-with-fallback) and [here](https://stackoverflow.com/a/58888772/12367873).