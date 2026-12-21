```css
display:grid;

grid-row-start:;
grid-row-end:;
grid-column-start:;
grid-column-end:;

grid-row:;
grid-row:span 2;
grid-row:1/4;
/*The item starts on row line 1 and ends on row line 4*/
/*Row lines: 1 | 2 | 3 | 4
Rows:          ↑   ↑   ↑
So from 1 to 4 = covers rows 1, 2, and */
grid-column:;
grid-colun: span 3;

grid-area:row-start/column-start/row-end/column-end;
grid-area: 3/1/7/7;
grid-area:3/1/-1/-1;

/* USED BY WHEN NEW ITEM IS ADDED*/
grid-auto-flow: column;
grid-auto-rows;;

grid-template-area:;
grid-template-row:;
grid-template-col:;
grid-gap:row col;
```

```CSS
1fr -> fractional unit
grid-template-col: 1fr 3px 1fr;
grid-template-col: 100px minmax(100px , 3fr);
grid-template-col: repeat(2,100px);
```

