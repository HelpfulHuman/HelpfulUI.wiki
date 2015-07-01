---
title: Selector Types
template: article.jade
---

# Selector Types

The following types of selectors are largely based on [--csstyle](http://www.csstyle.io/).  The goal of this style guide is to:

* ensure proper encapsulation of rules & mark up in order to reduce unintended cross-contamination of styles
* provide a self documenting code structure

## Components

Components are the primary pieces of your UI.  Ideally, everything should be decoupled and broken into its own component.  Components can also consist of other components, or even sub-components, as it makes sense to do so.  Examples of components could be small like custom "checkbox" or "radio" styles to larger pieces like a "type-a-head" or even "side nav".

Components are simply classes using the component name.  This class should also represent the top level element (and selector) for the entire component.

#### Stylus
```stylus
.foo
  display block
  margin 1em auto
```

#### CSS Output
```css
.foo {
  display: block;
  margin: 1em auto;
}
```

#### HTML
```html
<div class="foo">
</div>
```

## Parts

Components will almost always consist of nested elements, which we will refer to as "parts".  Parts are distinct from nested, or sub-components, in that they specifically belong to the component they are nested in and will not operate outside of the component context.

Parts are classes that have the component name and the part name concatenated together using double underscore (`__`) like so `.component-name__part-name`.

#### Stylus
```stylus
.foo
  &__message
    display block
    padding 1em
    background #eee
    color #333
```

#### CSS Output
```css
.foo__message {
  display: block;
  padding: 1em;
  background: #eee;
  color: #333;
}
```

#### HTML
```html
<div class="foo">
  <p class="foo__message">I am a message</p>
</div>
```

## Options

Often times a component may be needed in a variety of contexts with slight variations.  This is what "options" are for.  Options take a component and allows for the context's requirements to be applied as needed to the component and its parts.

Type modifiers are "compound" classes prefixed with `-`.

#### Stylus
```stylus
.foo
  &.\\-compact
    margin-top 0.25em
    margin-bottom @margin-top

  &.\\-compact &__message
      padding 0.5em
```

#### CSS Output
```css
.foo.\-compact {
  margin-top: 0.25em;
  margin-bottom: 0.25em;
}

.foo.\-compact .foo__message {
  padding: 0.5em;
}
```

#### HTML
```html
<div class="foo -compact">
  <p class="foo__message"></p>
</div>
```

## Tweaks

Tweaks are global utility classes that do not necessarily belong to a component.  Components can certainly dictate custom styling behavior when a tweak is applied, but it is not required.  Clear fixes, color class, responsive utilities (hide on mobile, hide on tablet, etc) and size classes are good examples of "tweaks".

Tweaks are classes that are prefixed with `+`.

_Need to ensure that starting classes with `+` works in IE8.  Fall back would be a class prefix of `u-`, example: `.u-blue`._

#### Stylus
```stylus
.\\+blue
  color blue

.foo
  &.\\+blue &__message
    background blue
    color #fff
```

#### CSS Output
```css
.\+blue {
  color: blue;
}

.foo.\+blue .foo__message {
  background: blue;
  color: #fff;
}
```

#### HTML
```html
<div class="foo +blue">
  I will be blue
  <p class="foo__message">
    I will have a blue background with white text
  </p>
</div>
```

## States

State are special classes that have specific "state" effect on an element.  For example, if you had an element that needed an visual on/off state controlled with Javascript, you would use a state modifier.

The "off" state should always be the default styling for an element with the "on" state being the result of a "compound selector".

#### Stylus
```stylus
/* off state */
.foo
  color red

  /* on state */
  &.is-active
    color blue
```

#### CSS Output
```css
/* off state */
.foo {
  color: red;
}

/* on state */
.foo.is-active {
  color: blue;
}
```

#### HTML
```html
<div class="foo">
  I am disabled and red
</div>

<div class="foo is-active">
  I am enabled and blue
</div>
```

## Locations

Locations are used to a denote a context for many components.  These will be most useful as a "page class" for when you need fine control over all component styles based on what page the user is currently on.

Locations are classes prefixed with `at-`.

#### Stylus
```stylus
.foo
  color red

.at-home
  .foo
    color blue
```

#### CSS Output
```css
.foo {
  color: red;
}

.at-home .foo {
  color: blue;
}
```

#### HTML
```html
<body>
  <div class="foo">
    I am red
  </div>
</body>

<body class="at-home">
  <div class="foo">
    I am blue
  </div>
</body>
```