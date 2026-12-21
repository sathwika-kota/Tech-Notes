A way to define function as values or variables.
```js
const hello = function(){
console.log("Hello");
}
hello();
```

```js
const hello = setTimeout(function(){
console.log("Hello");
},3000);
hello();
```
### Functions Declaration
```js
function hello(){
console.log("Hello");
}
```

```js
function hello(){
console.log("Hello");
}
setTimeOut(hello,3000);
```
