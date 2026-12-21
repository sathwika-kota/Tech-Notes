 allows a new class to inherit properties & methods from an existing class
  (parent → child) helps with code reusability

```js
class Animal {
    alive = true;
    
    eat() {
        console.log(`this ${this.name} is eating`);
    }

    sleep() {
        console.log(`this ${this.name} is sleeping`);
    }
}

class Rabbit extends Animal {
    name = "rabbit";
    run() {
        console.log(`this ${this.name} is running`);
    }
}

class Fish extends Animal {
    name = "fish";
    swim() {
        console.log(`this ${this.name} is swimming`);
    }
}

class Hawk extends Animal {
    name = "hawk";
    fly() {
        console.log(`this ${this.name} is flying`);
    }
}

const rabbit = new Rabbit();
const fish = new Fish();
const hawk = new Hawk();

rabbit.alive = false;

console.log(rabbit.alive);   // false
console.log(fish.alive);     // true

rabbit.eat();
rabbit.sleep();

fish.eat();
fish.sleep();

hawk.eat();
hawk.sleep();

rabbit.run();
fish.swim();
hawk.fly();
```
