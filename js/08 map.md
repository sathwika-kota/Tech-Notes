👉 Transforms every element  
👉 Returns a new array  
👉 Original array stays unchanged ( same length)

**Syntax**
```js
const newArray = array.map((element, index, array) => {
   return modifiedValue;
});

```

```js
const numbers = [1, 2, 3, 4, 5];

const squares = numbers.map(square);

function square(element) {
  return element ** 2;   // cleaner than Math.pow
}

console.log(squares);   // [1, 4, 9, 16, 25]
console.log(numbers);  // [1, 2, 3, 4, 5] (unchanged)

```

**date formatting (your logic was GOOD)**

```js
const dates = ["2024-01-10", "2025-02-20", "2026-03-30"];

const formattedDates = dates.map(formatDate);

function formatDate(element) {
  const parts = element.split("-");
  return `${parts[1]}/${parts[2]}/${parts[0]}`;
}

console.log(formattedDates);

```
