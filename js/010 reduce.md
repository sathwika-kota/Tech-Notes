reduce the element of an array into single value

```js
const prices = [5, 30, 10, 25, 15, 20];

const total = prices.reduce(sum, 0);

function sum(accumulator, element) {
  return accumulator + element;
}

console.log(total);   // 105

```

```js
accumulator = running result
element = next item
```

**Pro-level short-cut**
```js
const total = prices.reduce((a, b) => a + b, 0);
```
