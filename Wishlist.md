Wishlist
========

This is a list of useful things that should be implementable in 140 bytes. Help out and try your hand at one!

### Javascript Event Delegation

We currently have [event handlers](https://gist.github.com/968186), how about event delegation like jQuery's `.on()` and `.delegate()`?

###  A poker chance calculator

Poker chance calculator for four players while three cards are on river in less than 140 bytes. Function should returns an array of chance of player one to four. Function can get player hands like this

```javascript
function pokerChanceCalc(p1a, p1b, p2a, p2b, p3a, p3b, p4a, p4b, r1, r2, r3){
  //magic
  return [p1chance, p2chance, p3chance, p4chance];
}
```
`magic` part should be less than 140 bytes.

cards can be strings like `h0` for Ace of Hearts, `h3` for four of Hearts or `c11` for Queen of Clubs.
I don't know if we had an object for cards it would be easier to develop it or not? The cards object can be like this:

```javascript
c = {
  h:[0,1,2,3,4,5,6,7,8,9,10,11,12],
  c:[0,1,2,3,4,5,6,7,8,9,10,11,12],
  d:[0,1,2,3,4,5,6,7,8,9,10,11,12],
  s:[0,1,2,3,4,5,6,7,8,9,10,11,12],
}
```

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

### A chainable DOM utility

The most annoying part about document.createElement, appendChild and friends is that they're not chainable! I suspect that a wrapper that returns "this" a la jquery could be very lightweight indeed.

My real-life use case is bookmarklets, fwiw.

### A hash location history plugin

### ES5 polyfills

*__Note:__ See [kriskowal/es5-shim](https://github.com/kriskowal/es5-shim/blob/master/es5-shim.js) for conformant implementations, some of which are already <= 140 bytes.*

* Array.isArray => **[DONE](https://gist.github.com/1034882)**
* Array.prototype.forEach => **[DONE](https://gist.github.com/1037625)**
* Array.prototype.map => **[DONE](https://gist.github.com/1031568)**
* Array.prototype.filter => **[DONE](https://gist.github.com/1031656)**
* Array.prototype.every => **[DONE](https://gist.github.com/1037201)**
* Array.prototype.some => **[DONE](https://gist.github.com/1042874)**
* Array.prototype.reduce => **[DONE](https://gist.github.com/1043790)**
* Array.prototype.reduceRight **[IN PROGRESS](https://gist.github.com/1046891)**
* Array.prototype.indexOf => **[DONE](https://gist.github.com/1034425)**
* Array.prototype.lastIndexOf => **[DONE](https://gist.github.com/1034458)**
* Object.keys => **[DONE](https://gist.github.com/1034464)**
* Date.now => **[DONE](https://gist.github.com/1035932)**
* Date.parse (for ISO parsing) => **[IN PROGRESS](https://gist.github.com/1053863)**
* Date.prototype.toISOString => **[DONE](https://gist.github.com/1044533)**
* Date.prototype.toJSON => **[DONE](https://gist.github.com/2840114)**
* Function.prototype.bind => **[IN PROGRESS](https://gist.github.com/1039813)**
* String.prototype.trim => **[DONE](https://gist.github.com/1035982)**
* String.prototype.trimLeft => **[DONE](https://gist.github.com/1036520)**
* String.prototype.trimRight => **[DONE](https://gist.github.com/1036520)**

### A rounded-corner polyfill

### Parallel, serial, map, and other async helper functions

### Background Baseline Grid

A baseline grid enabler for use when developing CSS styles and conforming to a vertical rhythm.

### BitTorrent implementation 
A full-fledge bittorrent implementation.

Granted
=======

The following have been successfully golfed under 140 bytes.

### Animated loading bar/spinner

Animated spinner in 138 bytes: https://gist.github.com/998900 - with a little [CSS styling](http://jsfiddle.net/fgnass/9BkjZ/) it looks like Apple's activity indicator.

### URL Path Parsing

A function that fetches named (or keyed) path values from the current URL for use in routing now that we can use history push states.

```javascript
var page = uriPath(2); // example.com/path/value/34
var page = uriPath('page'); // example.com/key/value/page/34
```

[DONE](https://gist.github.com/1114620)

### Cross-browser base64 encoder and decoder (140 bytes each)

Encode: a function that takes the string input and map string `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`, return the base64 encoding. Bonus points for proper "=" padding. Accomplished [here](https://gist.github.com/999166), with most of the golfing action in this [sla.ckers](http://sla.ckers.org/forum/read.php?24,36342) thread.

Decode: the reverse of the above. Accomplished [here](https://gist.github.com/1020396).