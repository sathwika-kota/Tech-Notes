 creates a new Array by filtering out elements (length may change like shrink or remain same)
 ```js
 let numbers = [1,2,3,4,5,6,7];

let evenNumbers = numbers.filter(isEven);

function isEven(element) {
  return element % 2 === 0;
}

console.log(evenNumbers);

 ```

```js
const words = ["apple", "banana", "orange", "kiwi", "pomegranate", "coconut"];

const shortWords = words.filter(word => word.length <= 6);

console.log(shortWords);

```
