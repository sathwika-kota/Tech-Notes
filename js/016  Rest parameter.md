### Rest = PACKING
#### Rest parameters (`...`) — bundle values into an array

👉 Used in function parameters  
👉 Collects many arguments into ONE array

```js
function openFridge(...foods) {
  console.log(foods);
}

openFridge("pizza", "hamburger", "hotdog", "sushi");
```

### Combine Strings
```js
function combineStrings(...strings) {
  return strings.join(" ");
}

const fullName = combineStrings("Mr.", "SpongeBob", "SquarePants", "!!!");

console.log(fullName);
```

```js
function sum(...numbers) {
  let result = 0;

  for (let num of numbers) {
    result += num;
  }

  return result;
}

console.log(sum(1, 2, 3, 4, 5)); // 15
```
