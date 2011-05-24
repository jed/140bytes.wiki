Wishlist
========

This is a list of useful things that should be implementable in 140 bytes. Help out and try your hand at one!

### DOM builder

A function that turns a non-nested (fab)-style micro-DSL such as the following into a DOM, without using HTML.

```javascript
domBuilder(
  [/HTML/],
    [/HEAD/],
      [/TITLE/],
        "Wouldn't this be cool?",
      [],
    [],
    [/BODY/],
      [/DIV/, {id: "container"}],
        "Hello, world",
      [],
    [],
  []
)

```

### Cross-browser base64 encoder and decoder (140 bytes each)

Given the map string `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`, two implementations that encode and decode base64. Bonus points for proper "=" padding. 

### A hash location history plugin

### A rounded-corner polyfill

### Parallel, serial, map, and other async helper functions

### Animated loading bar/spinner