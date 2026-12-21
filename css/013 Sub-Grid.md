**Sub-grid** is value given to grid template rows and grid template property.
```html
<!doctype html>

<html lang="en">
  <head>
    <meta charset="UTF-8" />

    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <title>Document</title>

    <link rel="stylesheet" href="sy.css" />
  </head>
  <style>
    ::before,
    ::after {
      box-sizing: border-box;
    }

    * {
      margin: 0;
    }

    body {
      font-family: system-ui;

      width: 90%;

      margin-inline: auto;
    }

    img {
      max-width: 100%;

      display: block;
    }

    .wrapper {
      display: grid;

      grid-template-columns: repeat(4, 1fr);

      grid-template-rows: auto auto auto;

      gap: 1rem;

      margin-top: 5rem;
    }

    .box {
      border: 1px solid #ccc;

      border-radius: 6px;

      padding: 2rem;

      text-align: center;

      display: grid;

      grid-template-rows: subgrid;

      grid-row: 1/4;
    }
  </style>

  <body>
    <div class="wrapper">
      <div class="box">
        <h2>Hello, world</h2>

        <p>
          Lorem, ipsum dolor sit amet consectetur adipisicing elit. Nisi
          quibusdam, quas cumque nihil pariatur dolorem deserunt eligendi
          nesciunt, vitae soluta sunt assumenda. Minus expedita consequatur fuga
          qui non hic, mollitia soluta molestias commodi ex.
        </p>

        <img src="assests/weatherImages/Atmosphere.jpg" alt="AtmosphereImage" />
      </div>

      <div class="box">
        <h2>Hello, world</h2>

        <p>
          Lorem, ipsum dolor sit amet consectetur adipisicing elit. Nisi
          quibusdam, quas cumque nihil pariatur dolorem deserunt eligendi
          nesciunt, vitae soluta sunt assumenda. Minus expedita consequatur fuga
          qui non hic, mollitia soluta molestias commodi ex.
        </p>

        <img src="assests/weatherImages/drizzle.jpg" alt="drizzleImage" />
      </div>

      <div class="box">
        <h2>Hello, world</h2>

        <p>
          Lorem, ipsum dolor sit amet consectetur adipisicing elit. Nisi
          quibusdam, quas cumque nihil pariatur dolorem deserunt eligendi
          nesciunt, vitae soluta sunt assumenda. Minus expedita consequatur fuga
          qui non hic, mollitia soluta molestias commodi ex.
        </p>

        <img src="assests/weatherImages/clouds.jpg" alt="cloudsImage" />
      </div>

      <div class="box">
        <h2>Hello, world</h2>

        <p>
          Lorem, ipsum dolor sit amet consectetur adipisicing elit. Nisi
          quibusdam, quas cumque nihil pariatur dolorem deserunt eligendi
          nesciunt, vitae soluta sunt assumenda. Minus expedita consequatur fuga
          qui non hic, mollitia soluta molestias commodi ex.
        </p>

        <img src="assests/weatherImages/clear.jpg" alt="clearImage" />
      </div>
    </div>
  </body>
</html>

```

for better execution run it on vscode copy paste the code
