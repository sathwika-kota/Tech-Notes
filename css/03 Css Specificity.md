### 1. Css is read from top/bottom , hence the 2nd rule set is interpreted last . so we get green color for text in output

```html
<h1> hello </h1>
```

```css
h1 {
  color: red;
}
h1 {
  color: green;
}

```

### 2. Css uses an Algo ,"Point system called  Specificity".
```
/* style Attribute , id's , classes , elements */
---------------->
priority decreases in this direction
```

case 1:
```html
<h1 class ="title" id="title"> Hello </h1>
```

```css
/* 0 0 1 0 */
.title {
  color: red;
}

/* 0 0 0 1 */
h1 {
  color: green;
}

```
**Here the output is in red color**

case 2:
```css
/* 0 1 0 0 0 */
#title {
  color: red;
}
/* 0  0 1 0 */
.title {
  color: green;
}
/* 0 0 0 1 */
title {
  color: blue;
}

```
**Here , output is red**

case 3:
```html
<h1 class ="title" id="title" style = "color: pink"> Hello </h1>
```

```css
/* 0 1 0 0 0 */
#title {
  color: red;
}
/* 0  0 1 0 */
.title {
  color: green;
}
/* 0 0 0 1 */
title {
  color: blue;
}

```
**Here output is in pink**

#### To give priority according to our wish
 use `!important`

```css
h1{
color : green !important;
}
```

### 3.
```html
<ul>
  <li>
    <ol>
      <li>
        <ul>
          <li>
            <ol>
              <li>
                <ul>
                  <li>
                    <h1></h1>
                  </li>
                </ul>
              </li>
            </ol>
          </li>
        </ul>
      </li>
    </ol>
  </li>
</ul>

```

```css
/* 0 1 0 0 0 */
#title {
  color: red;
}
/* 0  0 1 0 */
.title {
  color: green;
}
/* 0 0 0 1 */
title {
  color: blue;
}
/* 0 0 0 11*/
ul li ol li ul li ol li ul li h1{
color : green;
}
```
**Output is still pink**

```css
/* 0 0 0 11*/
ul li ol li ul li ol li ul li h1{
color : green;
}
h1{
color : brown;
}
```
**Output is still green**

```css
/* 0 0 0 11*/
ul li ol li ul li ol li ul li h1{
color : green;
}
/* 0 0 0 11*/
ul li ol li ul li ol li ul li h1{
color : brown;
}
```
**Output is brown**
