reference to the object where this is used (the object depends on the immediate context)

` person.name = this.name`

```js
const person1 = {
    name: "spongebob",
    favfood: "hamburgers",

    SayHello: function() {
        console.log(`Hi! I'm ${this.name}`);
    }
}

person1.SayHello();
console.log(`Hi, I'm ${this.name}`);

SayHello: () => {
    console.log(`Hi I'm ${this.favfood}`)
}
// this keyword doesnt work with arrow func
```
