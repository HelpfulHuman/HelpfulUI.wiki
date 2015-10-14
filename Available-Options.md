Helpful UI offers the ability to provide configurations that can be utilized by Zero, Elements and other libraries or plugins that extend Helpful UI.  Helpful UI configurations are contained in a hash called `$hui`.

```
$hui = {
  // options
}
```

## base : hash

The base option is a hash that contains variables used to customize the Zero normalization sheet to meet your needs.  This hash also contains the root font size for your project that will be utilized by various functions like the `em()` and `rem()` helpers.

option | default | description
----- | ----- | -----
font-size | 16px | The root font size of your project
line-height | 1.45 | The base line-height used on the `<body>` tag
font-weight | normal | The base font-weight used on the `<body>` tag
font-style | normal | The base font-style used on the `<body>` tag
content-margin | 1.5em | The default margin space used between content blocks like lists and paragraphs


## colors : hash

The colors option is a hash that contains several key/value pairs that contain the color codes for various parts of your project.  A few colors are required for Zero to be able to generate your base stylesheet.  These colors and their defaults are listed below:

option | default | description
-----|-----|-----
body-text | #454545 | Default text color for the `<body>` tag
body-bg | #fff | Background color for the `<body>` tag
headings | #333 | Shared color for all headings 
links | #3498DB | Default color for hyperlinks

You're free to add more as needed to keep project colors in one place.

## controls : hash

Controls in this context refer to form controls.  More often than not, form controls share very similar styles to one another.  They often have the same height in order to be placed next to each other and typically share many other characteristics like height, padding, and border-radius.

To make it easier for everyone, Zero (and future plugins) reference these settings to style your form controls.

option | default | description
----- | ----- | -----
padding | 0.75em 1em | The padding used for form inputs and buttons
font-family | inherit | The fonts that will be used for form inputs and buttons
font-size | inherit | The font size that will be used form inputs and buttons
height | The height of non-textarea inputs and buttons
line-height | inherit | The line height used for textareas
color | inherit | The text color of form inputs and buttons by default
border-color | #ccc | The border color for form inputs
border-width | 1px | The border width for form inputs (buttons default to 1px)
border-radius | 3px | The border rounding for form inputs and buttons
hide-overflow | true | Hides overflow on buttons when set to `true` and replaces overflow with ellpsis

