Byte-saving Techniques
======================

Arguments
---------
* Use 1-letter positional arguments, in alphabetical order

Since arguments will need to be as short as possible, and will likely be reused within their lifetime, it's best to treat them as positionals instead of trying to give them meaning through their name.

```javascript
function(t,d,v,i,f){...} // before
function(a,b,c,d,e){...} // after
```

Variables
---------
### Use placeholder arguments instead of `var`

Save bytes on the `var` declaration by putting placeholder arguments in the function declaration.

```javascript
function(a){var b=1;...} // before
function(a,b){b=1;...}   // after
```

### Re-use variables where possible

Careful reuse of a variable that is no longer needed can save bytes.

```javascript
setTimeout(function(){for(var i=10;i--;)... }, a) // before
setTimeout(function(){for(a=10;i--;)... }, a)     // after
```

### Assign wherever possible

Since assignment returns the assigned value, perform assignment and evaluation at the same time to save bytes.

```javascript
a=this.localStorage;if(a){...} // before
if(a=this.localStorage){...}   // after
```

### Exploit coercion

Loops
-----
### Omit loop bodies

### Use `for` over `while`

`for` and `while` require the same number of bytes, but `for` gives you more control and assignment opportunity.

```javascript
while(i--){...} // before
for(;i--;){...} // after

i=10;while(i--){...} // before
for(i=10;i--;){...}  // after
```

### Use index presence to iterate arrays of truthy items

When iterating over an array of objects that you know are truthy, short circuit on object presence to save bytes.

```javascript
for(a=[1,2,3,4,5],l=a.length,i=0;i<l;i++){b=a[i];...}
for(a=[1,2,3,4,5],i=0;b=a[i++];){...}
```

Operators
---------
### Understand operator precedence

### Understand bitwise operator hacks

### Use `~` with indexOf to test presence

### Use `,` to chain expressions on one conditional line

### Use `void 0` instead of `undefined`

Numbers
-------
### Use `~~` and `0|` instead of `Math.floor`

Both of these operator combos will floor numbers (note that since `~` has lower precedence than `|`, they are not identical).

```javascript
rand10=Math.floor(Math.random())*10 // before
rand10=0|Math.random()*10           // after
```

### Use `AeB` format for large denary numbers

This is equivalent to `A*Math.pow(10,B)`.

```javascript
million = 1000000 // before
million = 1e7     // after
```

### Use `A<<B` format for large binary numbers

This is equivalent to A*Math.pow(2,B)`.
```javascript
color = 0x100000 // before
color = 1<<20    // after
```

Strings
-------
### Split using 0

Save two bytes by using a number as a delimiter in a string to be split.

```javascript
"alpha,bravo,charlie".split(",") // before
"alpha0bravo0charlie".split(0)   // after
```

Conditionals
------------
### Use `&&` and `||` where possible

```javascript
if(a)if(b)return c // before
return a&&b&&c     // after

if(!a)a=Infinity // before
a||(a=Infinity)  // before
```

Arrays
------
### Use elision

Array elision can be used in some cases to save bytes.

```javascript
[undefined,undefined,2] // before
[,,2]                   // after
```

Booleans
--------
### Use `!` to create booleans

`true` and `false` can be created by combining the `!` operator with numbers.

```javascript
[true,false] // before
[!0,!1]      // after
```

Functions
---------
### Use named functions for recursion

### Use named functions for saving state

If state needs to be saved between function calls, name the function and use it as a container.

```javascript
function(i){return function(){console.log("called "+i+"times")}}(0) // before
function a(){console.log("called "+(a.i=a.i+1||1)+"times")}         // after
```

### Omit `()` on `new` calls w/o arguments

`new Object` is equivalent to `new Object()`

```javascript
now = +new Date() // before
now = +new Date   // after
```

Host objects
------------
### Use host objects to avoid logic

Instead of writing your own logic, you can [use browser anchor elements to parse URLs](https://gist.github.com/964849), and [text nodes to escape HTML](https://gist.github.com/964847).

APIs
----
### Pass static data via argument where possible

### Use extra bytes to provide default values

Other resources
---------------
* [Ben Alman](http://twitter.com/cowboy)'s explanation of his [JS1K entry](http://benalman.com/news/2010/08/organ1k-js1k-contest-entry/)