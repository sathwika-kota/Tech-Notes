 getter = special method that makes a property readable
 setter = special method that makes a property writable
validate & modify a value when reading/writing a property

```js
class Rectangle {

    constructor(width, height) {
        this.width = width;
        this.height = height;
    }

    set width(newWidth) {
        if (newWidth > 0) {
            this._width = newWidth;   // private declaration style
        }
        else {
            console.error("Width must be a positive number");
        }
    }

    set height(newHeight) {
        if (newHeight > 0) {
            this._height = newHeight;
        }
        else {
            console.error("Height must be a positive number");
        }
    }

    get width() {
        return `${this._width.toFixed(1)}cm`;
    }

    get height() {
        return `${this._height.toFixed(1)}cm`;
    }

    get area() {
        return `${(this._width * this._height).toFixed(1)}cm²`;
    }
}

const rect = new Rectangle(3, 4);

console.log(rect.width);
console.log(rect.height);
console.log(rect.area);
```