## HTML Boilerplate (Base Page Structure)

Trigger: ;boiler

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Document</title>

  <!-- CSS -->
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Content goes here -->

  <!-- JS -->
  <script src="script.js"></script>
</body>
</html>
```

Why:
Creates a complete modern HTML page structure.

When to use:
Every new webpage or project.

Common mistakes:
• Forgetting viewport (breaks mobile layout)  
• Putting script in head (slows loading)  
• Missing lang attribute  

---

## HTML Boilerplate (Inline CSS + JS)

Trigger: ;boiler-inline

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Inline Demo</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #111;
      color: white;
      padding: 2rem;
    }

    .box {
      padding: 1rem;
      background: #222;
      border-radius: 10px;
    }
  </style>
</head>
<body>

  <div class="box">Hello World</div>

  <script>
    console.log("Page loaded!");
  </script>

</body>
</html>
```

Why:
Everything in one file — fast experiments.

When to use:
Learning, testing, quick UI ideas.

Common mistakes:
• Huge styles inline for big projects  
• Forgetting script at bottom  

---

## Image Tag

Trigger: ;img

```html
<img src="" alt="">
```

Why:
Used to display images — `alt` improves accessibility.

Common mistakes:
• forgetting alt text  
• using huge images without width/height

---

## Div Container

Trigger: ;div

```html
<div></div>
```

Why:
Generic block-level container.

When to use:
Grouping elements, layout sections.

Common mistake:
Using div when semantic tags like <section> or <article> are better.

---

## Anchor Tag

Trigger: ;a

```html
<a href=""></a>
```

Why:
Creates hyperlinks.

Common mistake:
Forgetting `https://` for external links.

---

## Button

Trigger: ;btn

```html
<button type="button"></button>
```

Why:
Interactive element for actions.

Common mistake:
Not specifying type inside forms (default becomes submit).

---

## Input Text

Trigger: ;input

```html
<input type="text" name="" id="">
```

Why:
Basic text input.

Common mistake:
Not connecting label using `for` attribute.

---

## Section

Trigger: ;section

```html
<section>
  <h2></h2>
  <p></p>
</section>
```

Why:
Semantic grouping of related content.

Better than div for meaningful structure.
