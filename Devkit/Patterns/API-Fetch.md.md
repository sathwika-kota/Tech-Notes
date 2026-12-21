# 🌐 API Fetch Pattern

Reusable template for making HTTP requests using fetch.

---

## 📦 Basic GET Request

```javascript
async function fetchData() {
  try {
    const response = await fetch("https://api.example.com/data");

    if (!response.ok) {
      throw new Error("Network response was not ok");
    }

    const data = await response.json();
    console.log(data);

  } catch (error) {
    console.error("Error:", error);
  }
}
```

---

## 🧠 Why this works

• `async/await` makes code readable  
• `response.ok` checks HTTP status  
• `try/catch` handles errors safely  
• `response.json()` converts response to usable data  

---

## 📌 When to use

✔ Getting data from backend  
✔ Fetching JSON APIs  
✔ Calling public APIs  

---

## 🔁 POST Request Example

```javascript
async function sendData() {
  try {
    const response = await fetch("https://api.example.com/data", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        name: "John",
        age: 25
      })
    });

    const result = await response.json();
    console.log(result);

  } catch (error) {
    console.error("Error:", error);
  }
}
```

---

## ⚠ Common mistakes

• Forgetting `await`
• Not checking `response.ok`
• Not setting headers for POST
• Forgetting to convert body using JSON.stringify()

---

## 🔗 Related Concepts

• Async/Await  
• Promises  
• HTTP Methods (GET, POST, PUT, DELETE)  
