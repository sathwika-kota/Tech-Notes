```js
Math.PI
Math.E
round()
floor()
ceil()
trunc()
pow(3,2)
sqrt(9)
log(9)
Sin(45)
Cos(45)
Tan(45)
abs(-56)
sign(-3.21) => -1
sign(3.21) => 1
sign(0) => 0
max(2,3,4) => 4
min(1,2,3) => 1
```


```js
let randomNum = Math.floor(Math.random()*6)
console.log(randomNum)
```

**Checked property** & **Ternary Operator**

```html
<input type="checkbox" id="agree">
<button onclick="checkStatus()">Check</button>
```

```js
<script>
function checkStatus() {
    const box = document.getElementById("agree");

    box.checked ? alert("Checkbox is checked ") : alert("Checkbox is NOT checked");
}
</script>

```

**Switch case**
```js
<input type="checkbox" id="agree">
<button onclick="checkStatus()">Check</button>

<script>
function checkStatus() {
    let status = document.getElementById("agree").checked;

    switch (status) {
        case true:
            alert("Checked ✅");
            break;

        case false:
            alert("Not checked ❌");
            break;
    }
}
</script>
```
