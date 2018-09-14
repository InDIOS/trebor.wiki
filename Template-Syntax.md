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

or if you want to escape some special attribute or evaluation from compilation just leaf the directive without a value:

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
### Loops
### Bind attributes
### Input values
### Events
### Element References
### Directives