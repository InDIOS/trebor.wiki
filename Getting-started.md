## Getting started

Once you have installed the module you can begin to do components for your application. Let's learn how do can do it.

First we need a workspace folder, so, let's do it

```bash
~$ mkdir trebor-example && cd trebor-example
```

Now we will create a file named `hello-world.html` in the workspace folder

```bash
~$ touch hello-world.html
```

It is time to work with a text editor now, so, open your favorite and put this code in the file:

```html
<!-- hello-world.html -->

<h1>Hello, {{ name }}!!</h1>

<script>
  export default {
    model: {
      name: 'World'
    }
  };
</script>
```
> Note: We will use `trebor` as a cli for simplicity but you can try it with `webpack` or `rollup` if you want.

Let's explain a little bit what is going on here:
* We have make an html file that looks like a Single file component, if you has been worked with Vue.JS.
* We have put a header 1 with some text and a mustache syntax variable named `name`
* We have created an script tag that export an object with a some structure

Well, because i like Vue and Angular syntax, some of expression are similar to the template syntax of one or other. This is pretty much simple to understand since they are very popular frameworks.

So, let's compile the file and look what happened

```bash
~$ trebor -i hello-world.html
```
> Note: Take a look to the options and how to use `trebor` typing `trebor -help` in the console.

After run the command we can see a file named `hello-world.umd.js` beside our html file:

```
trebor-example
├─ hello-world.html
└─ hello-world.umd.js
```
> Note: If you wish, you can take a look inside the `.umd.js` file and see what is going on in there.

Now let's try this new component in the browser. Make an `index.html` file and put this code in there:

```html
<!DOCTYPE html>
<html>
  <main></main>
  <script src="hello-world.umd.js"></script>
  <script>
    var hiThere = new HelloWorld();
    hiThere.$mount('main');
  </script>
</html>
```

Open the `index.html` in your favorite browser and see what happened. Play with the console and try to change the `name` like this:
```js
> hiThere.$set('name', 'somebody')
```

You should see how `'World'` was replaced with `'some body'` instantly. Is it not this fabulous? 👏😜

Now take a look to the [Template Syntax section](https://github.com/InDIOS/trebor/wiki/Template-Syntax) to see how work with other amazing things