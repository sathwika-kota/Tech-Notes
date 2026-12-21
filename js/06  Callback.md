callback is a function passed into another function and executed  later.

***The variable name inside callback must match the parameter you use.***

**Without Callback**
```js
function hello(){
  console.log("Hello");
}

function goodbye(){
  console.log("Goodbye");
}

hello();
goodbye();
```

**Simple Callback**

```js
function hello(callback){
  console.log("Hello");
  callback();
}

function goodbye(){
  console.log("Goodbye");
}

hello(goodbye);
```

 **with calculation**
 
```js 
sum(displayConsole, 1, 2);

function sum(callback, x, y){
  let result = x + y;
  callback(result);
}

function displayConsole(result){
  console.log(result);
}

```

