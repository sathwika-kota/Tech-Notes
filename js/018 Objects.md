A collection of related properties and methods can represent real world objects (people, products, places)

Object = { key: value function() }

```js
const person = {
    firstName: "Spongebob",
    lastName: "Squarepant",
    age: 30,
    isEmployed: true,
    sayHello: function() { 
        console.log("Hi! I'm spongebob");
    },

    SayHi: function() {
        console.log("Hi");
    }
};

console.log(person.firstName);
console.log(person.lastName);
console.log(person.age);
console.log(person.isEmployed);

console.log(person.sayHello());
console.log(person.SayHi());
```

