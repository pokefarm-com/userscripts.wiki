A few common things are "built-in" to PFQ's code and can be used by userscripts.

## User ID

The ID of the current user is available as `$.USERID`

This can be used to "scope" anything you put in `localStorage` to the current user:

```js
localStorage[$.USERID+".scriptName.someKey"] = "someValue";
```

## AJAX

While *generally* you should not be making AJAX requests, they *may* be permitted in certain limited uses, typically in response to user actions.

```js
ajax(file, data)
  .success(function(response) { /* ... */ })
  .failure(function(error) { /* return false to suppress default error dialog */ })
  .complete(function() { /* always runs regardless of outcome */ });
```

Each handler is optional, but you should *probably* have at least a `success` handler to do anything meaningful!

## Dialog

Making a dialog is done with the `new Dialog` constructor. Buttons are defined as an array of objects with a `text` and `action`. Additional handlers can be attached, as shown:

```js
const buttons = [];
buttons.push({ text: "Click me", action: function() {alert("Hi!");} });
buttons.push("cancel"); // shorthand for a right-aligned button labelled Cancel

const dialog = new Dialog(title, contentHTML, buttons);

dialog.opened(function(d) {
  // `d` is a jQuery object wrapping the dialog, so you can use d.find("...") to manipulate
  // elements of the created dialog box, such as to attach event listeners to components of the box
});
dialog.oncancel(function() { /* ... */ }); // called if a "cancel" shortcut button was defined and clicked
```

## Library functions

Some additional functions are defined as "libraries" - this includes Persistent Storage, and the PFQ API. Check the `lib` folder, as these are cleanly documented via JSDoc comments!