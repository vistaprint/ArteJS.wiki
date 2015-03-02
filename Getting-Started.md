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

====

## Calling methods

### Events

- [`arte.on("event"[, callback]);`](events/on)
- [`arte.off("event"[, callback]);`](events/off)
- [`arte.trigger("event");`](events/trigger)

#### Specific events

- [`arte.click( [callback] );`](events/click)
- ... 

----

### State methods

- [`arte.state()`](commands/state)
- [`arte.range()`](commands/range)

#### Specific state methods

- [`arte.bold`](commands/bold)
- [`arte.italic`](commands/italic)
- [`arte.underline`](commands/underline)
- [`arte.subscript`](commands/subscript)
- [`arte.superscript`](commands/superscript)
- [`arte.textAlign`](commands/textAlign)

