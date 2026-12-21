It **unpacks** values from arrays, strings, or objects  
👉 Turns a group into **individual elements**

...array  → takes items OUT of the array

```js
let a = [1, 2, 3];
let b = [...a];

b.push(4);

console.log(a); // [1,2,3]
console.log(b); // [1,2,3,4]
```

**Merge Arrays**

```js
let fruits = ["apple", "banana"];
let veggies = ["carrot", "potato"];

let food = [...fruits, ...veggies];

console.log(food);
```

**Math**
```js
let numbers = [10, 5, 20, 8];

console.log(Math.max(...numbers)); // 20
console.log(Math.min(...numbers)); // 5

```

**String -> array of letters**

```js
let name = "Bro";

let letters = [...name];

console.log(letters);
```

**Add Elements easily**
```js
let nums = [1, 2, 3];

nums = [0, ...nums, 4];

console.log(nums);
```

**Objects**
```js
let user = { name: "Sam", age: 20 };

let updatedUser = { ...user, age: 21 };

console.log(updatedUser);

```
