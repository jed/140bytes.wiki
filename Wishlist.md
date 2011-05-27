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

```javascript
domBuilder
  (/HTML/)
    (/HEAD/)
      (/TITLE/)
        ("Wouldn't this be cool?")
      ()
    ()
    (/BODY/)
      (/DIV/, {id: "container"})
        ("Hello, world")
      ()
    ()
  ()
```
### Cross-browser base64 encoder and decoder (140 bytes each)

Encode: a function that takes the string input and map string `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`, return the base64 encoding. Bonus points for proper "=" padding. [UPDATE] Much progress has been made [here](https://gist.github.com/989006), but it's still not cross-browser due to lack of executable RegExps in IE. Your golf help is needed!

Decode: the reverse of the above.

### A chainable DOM utility

The most annoying part about document.createElement, appendChild and friends is that they're not chainable! I suspect that a wrapper that returns "this" a la jquery could be very lightweight indeed.

My real-life use case is bookmarklets, fwiw.

### A hash location history plugin

### A rounded-corner polyfill

### Parallel, serial, map, and other async helper functions

### Animated loading bar/spinner