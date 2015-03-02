With:

```html
<div class="editor"></div>
```

and:

```js
var arte = new Arte('.editor');
```

then it doesn't create a internal element, but morphs the given element:

```html
<div class="editor arte-editor" contenteditable="true">
    <span class="arte-placeholder">Start something...</span>
</div>
```

If the element contains content instead of just whitespace, use it instead of the placeholder.

Example:

```html
<div class="editor">
  <h1>Hello, World!</h1>
  <p>Lorem ipsum</p>
</div>

<!-- becomes -->

<div class="editor arte-editor" contenteditable="true">
  <h1>Hello, World!</h1>
  <p>Lorem ipsum</p>
</div>
```

- After the initialization, the cursor should be placed at the end of the content.
- If the placeholder element is present, it should be cleaned after inserting anything else
- If the content is empty, show the placeholder again (same given at the options or default).

## Available options (with default options)

You can set custom options by passing an object with your options. Available options are listed at the [Options](options) page.

```js
arte = new Arte('.editor', {
  placeholder: "Start something..."
});
```

----

## Calling methods

### Core methods

- [`arte.html()`](core-html): Returns the html content of the current selection
- [`arte.text()`](core-text): Returns the text content of the current selection
- [`arte.destroy()`](core-destroy): Destroys the arte object and makes the element content non-editable

### Events

All events are editor wide and doesn't relate to the element current selection.

- [`arte.on("event", callback);`](events-on): set an event handler on the editor
- [`arte.off("event"[, callback]);`](events-off): unset an event handler on the editor
- [`arte.trigger("event");`](events-trigger): trigger an editor event

#### Specific events

You can find the following available events on ArteJS:

- [`arte.click();`](events-click): trigger a click event
- [`arte.click( callback );`](events-click): sets a click event handler
- [`arte.select();`](events-select): trigger a click event
- [`arte.select( callback );`](events-select): sets a select event handler 
- ... 

====

### State methods

- [`arte.state()`](core-state): returns an object with the current state of the object
- [`arte.state('property')`](core-state): returns the value for the given state
- [`arte.state('property', value)`](core-state): sets a value for the given state
- [`arte.range()`](core-range): returns an object with the current selection range

#### Specific state methods

- [`arte.bold`](commands-bold): toggles bold style on the current selection
- [`arte.italic`](commands-italic): toggles italic style on the current selection
- [`arte.underline`](commands-underline): toggles underline style on the current selection
- [`arte.subscript`](commands-subscript): toggles subscript style on the current selection
- [`arte.superscript`](commands-superscript): toggles superscript style on the current selection
- [`arte.textAlign()`](commands-textAlign): returns a text align style value for the current selection
- [`arte.textAlign( value )`](commands-textAlign): sets a text align style value for the current selection
- [`arte.font()`](commands-textAlign): returns the font family value for the current selection
- [`arte.font( value )`](commands-textAlign): sets a font family value for the current selection
- [`arte.size()`](commands-textAlign): returns a font size value for the current selection
- [`arte.size( value )`](commands-textAlign): sets a font size value for the current selection
- [`arte.color()`](commands-textAlign): returns a rgb color value for the current selection
- [`arte.color( value )`](commands-textAlign): sets a valid CSS color value for the current selection
- [`arte.bgcolor()`](commands-textAlign): returns a rgb background color value for the current selection
- [`arte.bgcolor( value )`](commands-textAlign): sets a valid CSS color value for the current selection background
- ...

----

## All content related methods

You can call methods related to the entire Arte content, regardless of the current selection using the `all` property.

```js
arte.all.text(); // returns the text value of the entire content regardless of the selected text
```

### Available methods

- [`arte.all.text`](core-all-text)
- [`arte.all.html`](core-all-html)
- ...

----

## 