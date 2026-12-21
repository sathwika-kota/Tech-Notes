```html
<body>
  <div>
    <h1></h1>
  </div>
</body>

```

```css 
body{
color : red;
}
```


```css
body{
color : red;
}
div{
color: purple;
}
```


```css
body{
color : red;
}
div{
color: purple;
border: 5px solid black;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inline Demo</title>

  <style>
    body{
color : red;
}
div{
color: purple;
border:5px solid black;
}
  </style>
</head>
<body>

  <div>Hello World</div>

  <script>
    console.log("Loaded");
  </script>

</body>
</html>

```
The below one is the exact output
![[csselements.png]]

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inline Demo</title>

  <style>
    body{
color : red;
}
div{
color: purple;
border:5px solid black;
}
h1{
border: inherit;
}
  </style>
</head>
<body>

  <div>Hello World</div>

  <script>
    console.log("Loaded");
  </script>

</body>
</html>

```
the below one is correct
![[csselements2.png]]

```
We found the difference because , div has an inheritance property implicitly and border doesnt have it implicitly
```
