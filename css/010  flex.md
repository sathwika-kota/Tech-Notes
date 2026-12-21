```css
display: flex
```
Turns container into a flex container.  
Creates **main axis** and **cross axis**.
![[flexDefault]]

```css
display: flex
flex-direction : column;
```
![[flexcol]]

```css
flex-direction :row/column/row-reverse/column-reverse;
/* Controls main axis direction*/
```

```css
justify-content : flex-start/flex-end/center/space-between/space-around/space-evenly;
/* Align items along main axis */
```

```css
align-items : flex-start / flex-end / center/ baseline / stretch(default)
/* Aligns items along cross-axis */
```

```css
align-self : center
```

- Aligns one single flex item on the **cross axis**.
- Overrides the container’s `align-items` value.
## Wrapping
#### flex-wrap
- `nowrap` (default) → all in one line
- `wrap` → moves to next line
- `wrap-reverse`

## Multi-line alignment
```css
align-content : flex-start/flex-end/center/space-between/space-around/space-evenly;
```
Works only when wrapping exists.
Controls space between rows.

## Spacing
#### gap
```css
gap : 1 rem;
```
## Order
Changes item position without HTML change.

```css
order: 2;
```

Lower number comes first.
## Flex Item Control

| Property    | Meaning        |
| ----------- | -------------- |
| flex-basis  | starting size  |
| flex-grow   | grow bigger    |
| flex-shrink | shrink smaller |
```css
flex : flex-grow flex-shrink flex-basis;
flex-grow : ;
flex-shrink:;
flex-basis:;
```
