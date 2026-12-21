Extract values from arrays & objects  
 then assign them to variables in a convenient way  
  
 [] → to perform array destructuring  
{} → to perform object destructuring

```js
let a = 1;
let b = 2;

[a, b] = [b, a];

console.log(a);
console.log(b);
```

#### Swapping two values in Array
```js
const colors = ["red", "green", "blue", "black", "white"];

[colors[0], colors[4]] = [colors[4], colors[0]];

console.log(colors);
```

### Assign Array elements to variable
```js
const colors = ["red", "green", "blue", "black", "white"];

const [firstColor, secondColor, thirdColor, ...extraColors] = colors;

console.log(firstColor);
console.log(secondColor);
console.log(thirdColor);
console.log(extraColors);
```

### Extracting values from Objects
```js
const person1 = {
    firstName: "spongebob",
    lastName: "squarepants",
    age: 30,
    job: "frycook"
};

const person2 = {
    firstName: "patrick",
    lastName: "star",
    age: 34
};

const { firstName, lastName, age, job } = person1;

//const { firstName, lastName, age, job = "Unemployed" } = person2;


console.log(firstName);
console.log(lastName);
console.log(age);
console.log(job);
```

```js
const { firstName, lastName, age, job = "Unemployed" } = person2;
```

### Destructuring in functional parameters
```js 
function displayPerson({ firstName, lastName, age, job }) {
    console.log(`name: ${firstName} ${lastName}`);
    console.log(`age: ${age}`);
    console.log(`job: ${job}`);
}

const person1 = {
    firstName: "spongebob",
    lastName: "squarepants",
    age: 30,
    job: "frycook"
};

displayPerson(person1);
```