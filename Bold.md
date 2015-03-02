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

arte.state("bold"); // returns bold state of selection
arte.state("bold", true); // make selection bold
arte.state("bold", false); // unbold selection

arte.bold(true); // abstraction for arte.state("bold", true);
arte.bold(); // equivalent of arte.state("bold", !arte.state("bold"));
```

Dealing with the entire content

```js
arte.all.text();
arte.all.html();
arte.all.state();