## Component declaration

Define a component in `trebor` is just write an html file. The structure of this file is quite simple. All the sections are optionals, even the template section. There are three part in a component file, `<style>`, `<script>` and the template content who is the rest of the file. Let's explain this with an example:

```html
<!-- The style section is were the component css is declared -->
<style>
  h1 { color: green }
</style>

<!-- This section is were the template is declared -->
<h1>Hello, {{ someBody }}!</h1>

<!-- The script section is were the component logic is declared -->
<script>
  export default {
    model: {
      someBody: 'World'
    }
  };
</script>
```

### Style section

In the style section all valid css is allowed and some tricks are included. One of them are the `Browser Prefixes` in the properties who can be easily declared using a one line notation. See below an example of this notation:

```html
<style>
  h1 { 
    color: green;
    /* 
      Look how in one line we can declare all browser prefixes: 
      (w: webkit, m: moz, s: ms, o: o) 
     */
    -wmso-user-select: none;
  }
</style>
```

The code above is transpiled to:

```html
<style>
  h1 { 
    color: green;
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    -o-user-select: none;
  }
</style>
```

### Script section

In this section all valid javascript code is permitted, the only two restriction are that the script must be unique and must export a object as default export:

```html
<script>
  // You can place any helper code here

  let model = {
    someBody: 'World'
  };

  export default { model };
</script>
```

The `ES2015` syntax can be used as well. Expressions like `Arrow function`, `Rest parameters` and `Spread Operators` can be used without fear and other features of the syntax too. The code of this section are trasnpiled with the TypeScript compiler, soo, you can write all the code that `TypeScript Language` acept.

### Template section

The template section are all the html code except the `<style>` and `<script>` tag. Order of the code does not make any change, you can choose the order of the tags and put them wherever you want.