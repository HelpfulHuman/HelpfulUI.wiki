Helpful UI offers the ability to provide configurations that can be utilized by Zero, Elements and other libraries or plugins that extend Helpful UI.  Helpful UI configurations are contained in a hash called `$hui`.

```
$hui = {
  // options
}
```

## font-size : unit

This is the base font size used in the `<body>` tag and is the fallback for functions like `em()` and `rem()`. 

## colors : hash

The colors option is a hash that contains several key/value pairs that contain the color codes for various parts of your project.  A few colors are required for Zero to be able to generate your base stylesheet.  These colors and their defaults are listed below:

option | default | description
-----|-----|-----
body-text | #454545 | Default text color for the body tag
body-bg | #fff | Background color for the body tag
headings | #333 | Shared color for all headings 
links | #3498DB | Default color for hyperlinks

You're free to add more as needed to keep project colors in one place.

## controls : hash

Controls in this context refer to form controls.  More often than not, form controls share very similar styles to one another.  They often have the same height in order to be placed next to each other and typically share many other characteristics like height, padding, and border-radius.

To make it easier for everyone, Zero (and future plugins) reference these settings to style your form controls.

option | default | description
----- | ----- | -----
height | 3em | The height of the form controls
padding | 1em | The padding used for form control inputs
border-radius | 0 | The border-radius applied to form control inputs
