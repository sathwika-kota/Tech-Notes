# CSS Units

CSS units are divided into two main types:
## 1. Absolute Units

Absolute units provide a **precise fixed size** that does not depend on other elements or screen size.

Common absolute units include:
- px (pixels) ✅ (most used)
- cm
- mm
- in (inches)
- pt
- pc
### Conversions
`1 inch = 2.54 cm`
Even though inches and cm are defined, the final output still depends on the **anchor unit → pixel (px)**.
So ultimately:
`pixel = final rendered unit`
> CSS internally calculates everything relative to pixels.
---
## 2. Relative Units

Relative units depend on:
- font size    
- parent element
- viewport (screen size)

Common relative units:
- em
- rem
- ch
- vw
- vh
- vmin
- vmax
- %
- ex
---
# em and rem (Important)

### em
- Relative to **parent element’s font-size**
- Also affects padding, margin, width, height
Example logic:
If parent font-size = `16px`  
Then:
```
1em = 16px 
2em = 32px
```
So everything scales based on parent.
---
### rem (Root em)

- Relative to **root element (`html`) font-size**
- Usually browser default:

```css
html font-size = 16px
```
So:
```css
1rem = 16px 2rem = 32px
```

✅ More predictable than `em`

---
# Why Use em/rem for Padding & Width?

When padding, margin, width are in `em` or `rem`:

- They scale automatically with font size
- Helps in responsive design
- Maintains proportions

---
# Example (Button Scaling)

Default:
```css
button {   font-size: 16px;   padding: 0.5em 1em; }
```
If font-size increases:
```css
button {   font-size: 20px; }
```
Padding also increases automatically 💡

---
# ch Unit
- `ch` measures width of the character `0` (zero)
- Used mainly for text width control

Example:
```css
p {   width: 60ch; }
```

Means:
→ width equal to 60 characters
Very useful for readable paragraphs.
---
# Viewport Units

### vw (viewport width)

```css
1vw = 1% of screen width
```
### vh (viewport height)
```css
1vh = 1% of screen height
```
### vmin
- Smaller of vw or vh
### vmax
- Larger of vw or vh
Used for full screen layouts & responsive scaling.
---
# Percentage (%)
- Relative to parent element’s size
Example:
```css
div {   width: 50%; }
```

Means half of parent width.

---
# Key Notes Summary

- Absolute units → fixed size
- Relative units → flexible & responsive
- px is anchor unit internally
- em → depends on parent
- rem → depends on root (html)
- ch→ text width based
- vw/vh → screen based