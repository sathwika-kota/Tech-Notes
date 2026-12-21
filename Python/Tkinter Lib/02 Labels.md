```python
from tkinter import *
window =Tk()

label = Label(window, text="Hello world")
label.pack()

label = Label(window, text="Hey jonny")
label.place(x=2 , y =2)

label = Label(window, text="Hey sunny")
label.grid(row=2 , column =3)

window.mainloop()
```

```python
from tkinter import *
window =Tk()

photo = PhotoImage(file='person.png')
label = Label(window, text="Hello world",
                      font=('Arial',40,'bold'),
                      fg='#00FF00',
                      bg='black',
                      relief=RAISED,#SUNKEN
                      bd=10, #border width
                      padx = 12,
                      pady = 12,
                      image =photo,
                      compound = 'bottom'#top #Is used to place the image relative to the text
).pack()

window.mainloop()
```



#[[pythonwindowloop3.png]]

