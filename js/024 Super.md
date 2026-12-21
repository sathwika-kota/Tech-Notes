 keyword is used in classes to call the constructor  
 or access the properties & methods of a parent (superclass)  
this = this object  
super = the parent

```js
class Animal {
    constructor(name, age) {
    }
}

class Rabbit extends Animal {
    constructor(name, age, runspeed) {
        this.name = name;
        super();
        this.age = age;
        this.runspeed = runspeed;
    }
}

class Fish extends Animal {
    constructor(name, age, swimspeed) {
        this.name = name;
        super();
        this.age = age;
        this.swimspeed = swimspeed;
    }
}
```

```js
class Animal {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    move(speed) {
        console.log(`The ${this.name} moves at a speed of ${speed} mph`);
    }
}

class Rabbit extends Animal {
    constructor(name, age, runspeed) {
        super(name, age);
        this.runspeed = runspeed;
    }

    run() {
        console.log(`This ${this.name} can run`);
        super.move(this.runspeed);
    }
}

class Fish extends Animal {
    constructor(name, age, swimspeed) {
        super(name, age);
        this.swimspeed = swimspeed;
    }
}

const rabbit = new Rabbit("rabbit", 1, 25);
const fish = new Fish("fish", 4, 12);

console.log(rabbit.name);
console.log(rabbit.age);
console.log(rabbit.runspeed);

rabbit.run();
```
