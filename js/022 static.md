When you use `static`:

-  It belongs to the **class**
-  It does NOT belong to individual objects
-  You don’t need to create an object to use it

```js
class MathUtil {

    static PI = 3.14159;

    static getDiameter(radius) {
        return radius * 2;
    }

    static getCircumference(radius) {
        return 2 * this.PI * radius;
    }

    static getArea(radius) {
        return this.PI * radius * radius;
    }
}

console.log(MathUtil.PI);
console.log(MathUtil.getDiameter(10));
console.log(MathUtil.getCircumference(10));
console.log(MathUtil.getArea(10));
```

```js
class User {

    static userCount = 0;

    constructor(username) {
        this.username = username;
        User.userCount++;
    }
}

const user1 = new User("spongebob");

console.log(user1.username);
console.log(user1.userCount);   // undefined

console.log(User.userCount);
```

```js
class User {

    static userCount = 0;

    constructor(username) {
        this.username = username;
        User.userCount++;
    }

    static getUserCount() {
        console.log(`There are ${User.userCount} users online`);
    }

    sayHello() {
        console.log(`Hello, my username is ${this.username}`);
    }
}

const user1 = new User("spongebob");
const user2 = new User("patrick");
const user3 = new User("sandy");

user1.sayHello();
user2.sayHello();
user3.sayHello();

User.getUserCount();
```
