1. Easy way = window Prompt
2. Professional  way = HTML textbox

```js
let Username;
username = window.prompt("what's your name ?");
console.log(username);

```

```html
<h1 id="myH1"></h1>
<label> Username : </label>
<input id ="mytext" > <br><br>
<button id="mySubmit">Submit</button>

```

```js
let username ;
document.getElementById("mySubmit").onclick = function{
username = document.getElementById("mytext").value;
console.log(username);
document.getElementById("myH1").tetContent = `Hello ${username}`
}
```
 