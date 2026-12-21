```css
h1{
color : red;
}
```
Here , h1 is the Selector
the content in the '{}' is property

##### Css elements
- Element Name
- Classes -> ' .classname {}'
- ID's -> '#{}'
- Attributes -> '[href] {}'
- GroupSelectors  ->' .title , # forth title {}'
- Universal Select   ->' * {}'
- Commbinator Selector :

```html
<h1 class ="h1"></h1>
<h2 class ="h2"></h2>
```

```css
.h1 + .h2 {
  color : red;
}
```
.h2 -> If this present only immediately after h1

```html
<div>
<h1 class ="h1"> </h1>
<h2 class ="h2"> </h2>
</div>
```

```css
.h1 ~ .h2 {
color : red;
}
```
~ -> General Sibling

```html
<div>
<h3 class ="h3"></h3>
<h4 class ="h4"></h4>
</div>
```

```css
div > .h4{
color : red;
}
```
 '>'  -> direct child combinator

Decendant Combinator Selector (" ")'space' -> this applied for grandChildren + children
```html
<h1></h1>
<h2></h2>

<div>
<h3>this is h3</h3>
<h4>this is h4</h4>
<ul>
<li>
<h4>this is h4</h4>
</li>
</ul>
</div>
```

```css
div .h4{
color :red;
}
```

