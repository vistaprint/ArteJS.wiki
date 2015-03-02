Makes the selected text bold.


```js
arte.text() // extract the selection text
arte.html() // extract the selection html
arte.destroy() // transforms the element in a non editable tag, 
```


```js
arte.state();
// Returns:
{
  bold: false,
  italic: false,
  ...
}

## Selection

To determine whether the selected text is composed entirely of bold text:
```
arte.state("bold");
```

To make the currently selected text bold:
```
arte.state("bold", true);
```

As a syntactical shortcut, the following can be used as well:
```
arte.bold(true);
```

To remove bold text from the current selection:
```
arte.state("bold", false);
```

As a syntactical shortcut, the following can be used as well:
```
arte.bold(false);
```

The following method will toggle bold on a selection.
```
arte.bold(); // equivalent of arte.state("bold", !arte.state("bold"));
```

*Note:* When toggling bold using the above method in a run of text that contains bolded and unbolded text, it will first set all text to bold, then function as expected on all subsequent toggles.