### static(default)

Element follows normal document flow.  
No top/right/bottom/left or z-index works.
---
### relative
Element stays in normal flow but can be moved using top , left , etc.  
Original space is still reserved.

---
### absolute

Element is removed from normal flow.  
Positioned relative to nearest positioned parent (relative, absolute, fixed, sticky).  
If none → relative to body.
---
### fixed
Element positioned relative to viewport (screen).  
Does not move when scrolling.
---
### sticky
Acts like `relative` initially.  
Becomes `fixed` when scroll reaches defined point (`top`, etc).  
Stops when parent container ends.
---
# Important Rule

> Absolute elements position relative to nearest parent that is NOT `static`.

---
# Common Pattern

`.parent { position: relative; } .child { position: absolute; }`

---
# Z-index

Controls stacking order of positioned elements.  
Higher value = on top.  
Negative = behind.
---
refer `slaying the dragon` youtube video 
or w3 school