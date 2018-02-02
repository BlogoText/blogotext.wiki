> **!** This document is being written and can be expanded or completely rewritten
> **!** This feature will only be available from BlogoText 3.8.

***
Before version 3.8 of BlogoText, the icons used a font file, from material design (google). But this type of use is pretty boring (file weight, boring to add / modify an icon ...) and thanks to better support for SVG by browsers, we have abandoned this system for the benefit of SVG.

### about icons?

 - The icons come from https://material.io/icons/ (we can use other sources) in SVG format.
 - The svg files are placed in `admin / theme / icons /`.
 - The HTML template will use the file `admin / theme / icons.svg.php` and not directly each individual icons.
 - The `admin / theme / icons.svg.php` script retrieves the SVG files contained in` admin / theme / icons / `, cleans them, compresses them (slightly), modifies them and returns a single SVG file containing all the icons (`<svg>` is converted to `<symbol>`)

### HTML integration

To embed an icon, we use the HTML structure `<svg> <use> </ use> </ svg>`.
A PHP function makes it easy to create this `tpl_ico_tag_svg ($ ico, $ title = '')` structure.
A JavaScript function makes it easy to create this `tpl_ico_tag_svg (ico, title)` structure.

### Some specifics of our method

  - The name of the SVG files is used to define the ID of the corresponding symbol, after some modifications, for example:
For an `ic_check_circle_48px.svg` file, the ID will be` check_circle`.
  - The HTTP request to the file `admin / theme / icons.svg.php` requires a` v` parameter in the URL in order not to be bothered by cache systems (BT, client ...). This parameter is connected to the version of BlogoText, so for version 3.8, the URL will be `admin / theme / icons.svg.php? V = 3.8.0`
  - If the client supports it, the content of `admin / theme / icons.svg.php` will be compressed (GZIP)

### pros and cons

  - pros: easier modifications (adding, updating an icon ...).
  - pros: less CSS
  - pros: SVG file lighter than file make
  - pros: customization (animation, colors ...)
  - cons: HTML a bit heavier
  - cons: bad support for old browsers (we do not care for the admin part of BT)