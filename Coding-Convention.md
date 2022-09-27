# Layout Conventions

**HTML:**

* All HTML documents must use two spaces for indentation and there should be no trailing whitespace. HTML5 syntax must be used and all attributes must use double quotes around attributes.

 `<video autoplay="autoplay" poster="poster_image.jpg">
     <source src="foo.ogg" type="video/ogg">
     </video>`

* HTML elements should be used where appropriate reserving `<div>` and `<span>` elements for situations where there is no semantic value
* All documents must be using the HTML5 doctype and the <html> element should have a `"lang"` attribute. The `<head>` should also at a minimum include 
`"viewport"` and `"charset"` meta tags.

**CSS:**

**Formatting**

All CSS documents must use two spaces for indentation and files should have no trailing whitespace. Other formatting rules:

* 	Use soft-tabs with a two space indent.
* 	Use double quotes.
* 	Use shorthand notation where possible.
* 	Put spaces after : in property declarations.
* 	Put spaces before {i	Use soft-tabs with a two space indent.
* 	Use double quotes.
* 	Use shorthand notation where possible.
* 	Put spaces after : in property declarations.
* 	Put spaces before {in rule declarations.
* 	Use hex color codes #000 unless using rgba().
* 	Always provide fallback properties for older browsers.
* 	Use one line per property declaration.
* 	Always follow a rule with one line of whitespace.n rule declarations.
* 	Use hex color codes #000 unless using rgba().
* 	Always provide fallback properties for older browsers.
* 	Use one line per property declaration.
* 	Always follow a rule with one line of whitespace.


# Comment
**HTML:**

* Short comments should be written on one line, like this:

          `<!-- This is a comment -->`

* Comments that spans more than one line, should be written like this:


`<!--This is a long comment example. This is a long comment example. This is a long comment example. This is a long comment example.-->`


* Long comments are easier to observe if they are indented with two spaces.

**CSS:**

* Comments should be used liberally to explain anything that may be unclear at first glance, especially IE workarounds or hacks.

`.prose p {
  font-size: 1.1666em /* 14px / 12px */;
}
.ie7 .search-form {
  /*
    Force the item to have layout in IE7 by setting display to block.
    See: http://reference.sitepoint.com/css/haslayout
  */
  display: inline-block;`

