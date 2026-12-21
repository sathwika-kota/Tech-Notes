```python
from tkinter import *
window =Tk()

button = Button(window , text="submitBtn",font=('Consolas',25),width=3).pack(side=TOP)

button = Button(window , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)

button = Button(window , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)

button = Button(window , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)
window.mainloop()
```

### After using Frames

```python
from tkinter import *
window =Tk()

frame = Frame(window, bg="pink",bd=5,relief=SUNKEN)
frame.pack(side=BOTTOM)

button = Button(frame, text="submitBtn",font=('Consolas',25),width=3).pack(side=TOP)

button = Button(frame , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)

button = Button(frame , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)

button = Button(frame , text="submitBtn",font=('Consolas',25),width=3).pack(side=LEFT)
window.mainloop()
```
