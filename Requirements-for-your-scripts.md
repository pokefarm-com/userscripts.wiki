# Page restriction
Your script will not be approved if it runs outside of it's use-case, this can be done with this example placed at the top of the script:

```js
// Array of allowed path regex patterns
const allowedPaths = [
    /^\/summary\/\d+$/, // matches /summary/[id] where [id] is one or more digits
    /^\/party$/         // matches /party exactly
];

// Check if the current path matches any allowed pattern
if (!allowedPaths.some(pattern => pattern.test(location.pathname))) return;
```
