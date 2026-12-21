# 🧩 Card UI Pattern

A reusable content container used everywhere in modern UIs.

---

## 📦 Basic Card Structure

```html
<div class="card">
  <h3>Title</h3>
  <p>Description text goes here.</p>
  <button>Action</button>
</div>
```

---

## 🎨 Card Styling

```css
.card {
  padding: 1rem;
  border-radius: 12px;
  background: #222;
  color: white;
  max-width: 300px;
}

.card button {
  margin-top: 0.5rem;
}
```

---

## 🧠 Why this works

• Padding creates space  
• Rounded corners feel modern  
• Dark background gives contrast  
• Max width keeps layout clean  

---

## 📌 Use cases

✔ Product boxes  
✔ Profile cards  
✔ Dashboard widgets  
✔ Blog previews  

---

## 🔁 Variations

### Light version

```css
.card {
  background: #f5f5f5;
  color: #111;
}
```

---

## ⚠ Common mistakes

• No padding  
• Huge width  
• Low contrast text  
