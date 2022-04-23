Assuming you have an artware.js project setup, start by creating a new JavaScript file in the `/js/options` directory which looks like this:
```js
window.options.EXAMPLE = {
  name: 'EXAMPLE',
  state: {
    // optional state properties go here
  },
  run: function (e) {
    // create and return a valid HTML element here
  }
}
```
Replace `EXAMPLE` with the name of your option, your JavaScript file's name should match that of your filter. This name should be written in lower case and not contain any spaces (use [camel case](https://en.wikipedia.org/wiki/Camel_case) for names containing more than one word).

Your option's object should contain the following properties:

| property | type | description |
|:---:|:---:|:---:|
| `name` | string | the display name as it will appear in the app's menu |
| `state` | object | your option's internal state (optional) |
| `run` | function | the code to execute when the user chooses this option from the menu |

Once you've finished creating your JavaScript file containing a option object you can add it to the Artware app by updating the app's `/js/settings.json` file and adding your option's name (which should also match your filename) as a string in the setting's `options` array. Then refresh your app and you should see your new filter appear in the app's filters menu.

**NOTE**: your browser may cash the `/js/settings.json` file, if this happens you'll need to replace the cached file with the new one by requesting it directly in a separate tab in your browser, for example, by visiting: http://localhost:8000/js/settings.json (replacing '8000' with your local development server's port number)

### the `run` function

The primary purpose of option modules is to create custom UI (user interface) elements the user can use to adjust the app's internal state. These UI elements can be created from any HTML/CSS code. The run function is where you create the UI elements, it should create and return a valid *HTMLElement*. You can use the Web's [DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction) to create your HTML/CSS UI via JavaScript.

For example, the following option creates a slider (aka [input range](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range))  that adjust's the app's [lineWidth](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineWidth).

```js
window.options.strokeWeight = {
  name: 'stroke weight',
  run: function (e) {
    // create the HTML template for this options UI
    const ele = document.createElement('div')
    ele.innerHTML = `
      <style>
        .pencil-options {
          padding: 10px;
        }
      </style>

      <div class="pencil-options">
        <input type="range" min="1" max="100" value="${e.ctx.lineWidth}">
      </div>
    `

    // when the user adjusts the slider (ie. when it's "input" event fires)
    // adjust the app's canvas context properties accordingly
    const slider = ele.querySelector('input')
    slider.addEventListener('input', () => {
      e.ctx.lineCap = 'round'
      e.ctx.lineJoin = 'round'
      e.ctx.lineWidth = slider.value
    })

    return ele
  }
}
```

### the `state` object

Just like "tools", options can also have an internal `state` object to keep track of specific data pertaining to the specific option. Some of the app's state is stored in the canvas's context object itself, things like the currently selected colors (via `fillStyle` and `strokeStyle`) or line options like the `lineCap`, `lineJoin` and `lineWidth` as demonstrated above in the **strokeWeight** option example.

But say for example you want to store a string of text locally that the user can edit through an option, this data (the string of text) can be stored in the options `state` object, like this:

```js
window.options.textField = {
  name: 'text options',
  state: {
    text: ''
  },
  run: function (e) {
    const ele = document.createElement('div')
    ele.innerHTML = `
      <style>
        .text-field {
          padding: 10px;
          border-radius: 15px;
        }
      </style>

      <input
        type="text"
        placeholder="type your text"
        class="text-field"
        oninput="window.options.textField.state.text = this.value">
    `
    return ele
  }
}
```

Also, keep in mind that the browser's DOM API, can be used to create HTML templates in a *declarative* style (as demoed in the examples above), but can also be used in a more *imperative* style as well. The example below produces the exact same option as the example above, except that the code is written in an imperative style.

```js
window.options.textField = {
  name: 'text options',
  state: {
    text: ''
  },
  run: function (e) {
    const ele = document.createElement('input')
    ele.setAttribute('type', 'text')
    ele.setAttribute('placeholder', 'type your text')
    ele.style.padding = '10px'
    ele.style.borderRadius = '15px'
    ele.addEventListener('input', function () {
      e.state.text = this.value
    })
    return ele
  }
}
```
