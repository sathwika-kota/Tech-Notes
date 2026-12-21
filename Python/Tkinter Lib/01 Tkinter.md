`Widgets` = GUI elements : buttons , Textboxes , Labels , images . 
`Windows` = Serves  as a container  to hold or contain these widgets.

#### Window

```Python
from tkinter import *
window = Tk() #instantiate an instance of a window
window.geometry("420x420")
window.mainloop() # Dispalys our window ,also listen to the events etc
```
##### Why is `mainloop()` written at the bottom ?
 First → build the GUI
Then → run the GUI
![[pythonwindowloop.png]]
=> To set the Title
=> To set the Icon
```python
from tkinter import *
window = Tk() #instantiate an instance of a window
window.geometry("420x420")
window.title("Sathwika's First GUI Application")
icon = PhotoImage(file='logo.png')
window.iconphoto(True,icon)
window.mainloop() # Dispalys our window ,also listen to the events etc
```
![[pythonwindowloop2.png]]
**tkinter cannot dispaly raw image files directly**
hence , they are converted into `PhotoImage` object.
PhotoImage supports `.png , .gif , .ppm , .pgm`.
donot support `.jpg , .jpeg, .webp , .bmp`.
hence , we need to use pillow (PIL)
```python
from PIL import Image, ImageTk

img = Image.open("photo.jpg")
tk_img = ImageTk.PhotoImage(img)

Label(root, image=tk_img).pack()
```

```python
from tkinter import *
window = Tk() #instantiate an instance of a window
window.geometry("420x420")
window.title("Sathwika's First GUI Application")
icon = PhotoImage(file='logo.png')
window.iconphoto(True,icon)
window.config(background="black")# can use hashcodes aswell
window.mainloop() # Dispalys our window ,also listen to the events etc
```
`window.config()` is a method used to change or update the properties (settings) of a Tkinter window or widget after it has been created.like width , height , bg etc
