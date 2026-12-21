`forEach()` runs a function **once for every element in an array**
**Syntax**
```js
array.forEach(function(element, index, array) {
   // code here
});

```

| Parameter | Meaning        |
| --------- | -------------- |
| element   | current item   |
| index     | position       |
| array     | original array |
```js
let numbers = [1, 2, 3, 4, 5];

numbers.forEach(display);

function display(element) {
  console.log(element);
}
```

```js
let numbers = [1, 2, 3, 4, 5];

numbers.forEach(double);

function double(element, index, array) {
  array[index] = element * 2;
}

console.log(numbers);

```

```js
let fruits = ["apple", "orange", "banana", "coconut"];

fruits.forEach(display);

function display(element) {
  console.log(element);
}
```

```js
let fruits = ["apple", "orange", "banana", "coconut"];

fruits.forEach(upperCase);

function upperCase(element, index, array) {
  array[index] = element.toUpperCase();
}

console.log(fruits);
```

