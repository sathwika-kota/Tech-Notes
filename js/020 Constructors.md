 Special method for defining the properties & methods of objects .
 
```js
function Car(make, model, year, color) {

    this.make = make,
    this.model = model,
    this.year = year,
    this.color = color,

    this.drive = function() {
        console.log("Your car model is " + this.model)
    }
}

const car1 = new Car("ford", "Mustang", 2024, "red");

car1.drive();

console.log(car1.make);
console.log(car1.model);
console.log(car1.year);
console.log(car1.color);
```

