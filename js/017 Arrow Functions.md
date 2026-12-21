concise way to write functional expression
#### Normal
```js
const hello = function(){
console.log("Hello");
}
hello();
```

```js
setTimeout (function(){
console.log("Hello");},3000);
})
```
### arrow
```js
const hello =()=>console.log("Hello");
hello();
```

```js
const hello = (name)=> console.log(`Hello ${name}`);
hello("Bro");
```

```js
const hello = (name , age)=>{
console.log(`Hello ${name}`);
console.log(`You're ${age} years old`);
}
hello("Bro",25);
```

```js
setTimeout (()=>console.log("Hello"),3000);
```

```js
const numbers =[1,2,3,4,5,6]
const squares = numbers.map((element)=>Math.pow(element),2);
console.log(squares);
```
