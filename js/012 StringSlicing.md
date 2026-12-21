# `slice()` — extract part of a string

### Syntax

`string.slice(start, end)`

⚠️ `end` is **NOT included**

```js
const fullName = "Bro Code";

const firstName = fullName.slice(0, 3);
const lastName  = fullName.slice(4);

console.log(firstName); // Bro
console.log(lastName);  // Code
```
