```js
function HBD(name, age) {
  console.log("Happy Birthday!");
  console.log(`Happy birthday ${name}`);
  console.log(`You are ${age} years old`);
}

HBD("Brocode", 25);
HBD("Patrick", 37);
```


### Arrays 
```js
let fruits = ["apple", "orange", "banana"];

fruits.push("coconut");   // add end
fruits.pop();             // remove end

fruits.unshift("mango"); // add start
fruits.shift();          // remove start

console.log(fruits.indexOf("apple")); // 0
```

## Variable scope

```js
let globalVar = 10;

function test() {
  let localVar = 5;
}
```
👉 localVar only exists inside function  
👉 globalVar exists everywhere

### Looping Arrays
```js
for (let fruit of fruits) {
  console.log(fruit);
}
```


### Sorting
```js
fruits.sort();        // alphabetical
fruits.reverse();    // reverse order
```

