`command` = **action to perform when user clicks**

```python
def greet(name):
    print("Hello", name)

btn = tk.Button(root, text="Click", command=lambda: greet("Sathwika"))
btn.pack()
```


```python
var = tk.IntVar()

def status():
    print(var.get())

chk = tk.Checkbutton(root, text="Accept", variable=var, command=status)
chk.pack()
```
