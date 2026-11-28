ZevHeiTC Webfont
======================

## About

This package contains the webfont version of [Zev Hei TC (宙黑體)](https://github.com/chiron-fonts/zev-hei-tc).

This package provides the webfont (WOFF2) build of the font. It utilizes Unicode-range subsetting technology to reduce
download size and improve loading performance. Check out the
project's [Github repository](https://github.com/chiron-fonts/zev-hei-tc) for a complete README (in Chinese only).

## Usage

To use this webfont, install the package first:

```bash
npm install zev-hei-tc-webfont
```

Then, include the `css/vf.css` file in your web page. For instance, if you use [webpack](https://webpack.js.org/), you
would import the font's CSS file with the following statement:

```css
@import '~zev-hei-tc-webfont/css/vf.css';
```

Finally, set the `font-family` property to `ZevHeiTC-F Web` or ZevHeiTC-N Web`:

```css
body {
    font-family: "ZevHeiTC-F Web", sans-serif; # For the "F" variant
    font-family: "ZevHeiTC-N Web", sans-serif; # For the "N" variant
}
```

You can use the `font-weight` CSS property to set the desired boldness. Valid values are from 200 to 900.

In addition, you can tweak the font-width via the `font-width` property, and the ideograph spacing through the `PADG` axis. For instance:

```css
p {
    font-width: 75%;
    font-variation-settings: "IDSP" 10;
}
```

## License

ZevHei TC is licensed under the SIL Open Font License, Version 1.1. The full text of the license is available
at [https://scripts.sil.org/OFL_web](https://scripts.sil.org/OFL_web).
