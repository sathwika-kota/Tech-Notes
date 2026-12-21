(ES6 feature) provides a more structured & cleaner way to work with
 objects compared to traditional constructor functions
ex: static keyword, encapsulation, inheritance

```js
class Product {

    constructor(name, price) {
        this.name = name;
        this.price = price;
    }

    displayProduct() {
        console.log(`product: ${this.name}`);
        console.log(`price: $${this.price}`);
    }

    calculateTotal(salesTax) {
        return this.price + (this.price * salesTax);
    }
}

const product1 = new Product("Shirt", 19.99);
product1.displayProduct();
console.log(product1.calculateTotal(salesTax));
```