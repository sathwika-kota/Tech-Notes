Calling multiple methods in one line because each returns a value.

**Without chaining (what you wrote)**
```js
let username = window.prompt("Enter your username:");

username = username.trim();

let letter = username.charAt(0);
letter = letter.toUpperCase();

let extraChars = username.slice(1);
extraChars = extraChars.toLowerCase();

username = letter + extraChars;

console.log(username);

```

**With chaining (clean + pro)**
```js
let username = window.prompt("Enter your username:");

username =
  username.trim().charAt(0).toUpperCase() +
  username.trim().slice(1).toLowerCase();

console.log(username);
```


### Equality Operators
| Operator | Checks              |
| -------- | ------------------- |
| =        | assignment          |
| ==       | value only          |
| ===      | value + type (BEST) |
| !=       | not equal           |
| !==      | strict not equal    |
```js
5 == "5"   // true
5 === "5"  // false
```

```js
let username = "";

while (username === "") {
  username = window.prompt("Enter your name");
}

console.log("Hello " + username);
```
