```css
--variable-name
```

### Declaring Variables (usually in `:root`)
`:root` = global scope (whole website)

```css
:root {
  --clr-dark: #020617;
  --clr-light: #f1f5f9;
  --clr-slate: #94a3b8;
  --clr-primary: #4f46e5;
}
```

```css
.title {
  color: var(--clr-light);
}
```
