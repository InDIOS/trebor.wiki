## Template Syntax

Because `trebor` work with html code, it template syntax is based on some special attribute declaration and a Mustache like syntax interpolation in texts. Every element attribute starting with some of this charaters [`$`, `:`, `@`, `#`] are parsed and evaluated by the instance where it is declared. See how work each one:

### Interpolation

The interpolation text is as simple as type some javascript expression inside a Mustache like syntax (double curly braces):

```html
<h1>Some interpolated {{ 'text' }}</h1>
```
or using a variable declared in the component instance like this

```html
<h1>Some interpolated {{ text }}</h1>
```

Everything inside `{{...}}` will be treated as javascript code in the **`instance scope`** and will be replaced by its value in the text.

### Insert HTML

If you want insert a piece of html code you must use the `$html` special attribute (directive):

```html
<div $html="<p>Some text inserted from component instace</p>"></div>
<!-- this will be rendered in  -->
<div>
  <p>Some text inserted from component instace</p>
</div>
```

or if you want to escape some special attribute or evaluation from compilation just leave the directive without a value:

```html
<div $html>
  <p>Some text escaped of {{ compilation }}</p>
</div>
<!-- this will be rendered in  -->
<div>
  <p>Some text escaped of {{ compilation }}</p>
</div>
```

See how the Mustache syntax was not touched and rendered as is.
 
The value of the `$html` directive can be a javascript expression that return a string with the html to be inserted or none if you want escape expressions.

### Conditionals

For control what is show in some cases the `if else` statement is very powerfull, for that cases `trebor` has some directive.

The `$if` directive work like an `if`, it's take an expression that evaluate to true or false and, in case of the value be truth, show the element:

```html
<h1 $if="thruty">This is shown</h1>
<h1 $else>This other is shown</h1>
```

In this case, the `$if` directive is used alongside of an `$else` to simulate a conditional, but in some cases it can be used alone, to show or not an element:

```html
<h1 $if="thruty">This is shown only if evaluate to true</h1>
```

Other usefull directive is `$else-if` that work as an `else if` condition:

```html
<h1 $if="thruty === 'true'">This is shown</h1>
<h1 $else-if="thruty === 'false'">This other is shown</h1>
<h1 $else>Then this is shown</h1>
```

If you want to show a serie of elements, use a `<template>` element with this directives:

```html
<template $if="thruty === 'true'">
  <p>This is shown</p>
  <span>and this too</span>
</template>

<template $else-if="thruty === 'false'">
  <p>This other is shown</p>
  <span>and this other too</span>
</template>

<template $else>
  <p>Then this is shown</p>
  <span>and this too</span>
</template>
```

> Note: `$else-if` and `$else` are invalid if they are not preceded with an `$if`. This type of mistake provocate an error in compilation time.

### Loops

Make a loop with `trebor` is very simple and intuitive. With the `$for` directive you can iterate over arrays or over objects and have control of the values.

```html
<ul>
  <li $for="item in items">
    {{ item }}
  </li>
</ul>
```

In some cases is necessary have access to the loop `index`. To do that you have to provide an argument next to the iterable variable like this:

```html
<ul>
  <li $for="(item, i) in items">
    {{ i + 1 }}. {{ item }}
  </li>
</ul>
```

When you iterate over an object, this second argument becomes the key of the property analized:

```html
<ul>
  <li $for="(value, key) in obj">
    {{ key }}: {{ value }}
  </li>
</ul>
```

You can iterate over a number, range, array or object expressions too if you want a faster loop:

```html
<!-- over an array expression -->
<ul>
  <li $for="value in [1, 2, 3, 4, 5]">
    {{ value }}
  </li>
</ul>
<!-- over a object expression -->
<ul>
  <li $for="(value, key) in { a: 'a', b: 'b' }">
    {{ key }}: {{ value }}
  </li>
</ul>
<!-- over a number -->
<ul>
  <li $for="value in 5">
    {{ value }}
  </li>
</ul>
<!-- over a range -->
<ul>
  <li $for="value in 1..5">
    {{ value }}
  </li>
</ul>
```

### Bind attributes
### Input values
### Events
### Element References
### Directives