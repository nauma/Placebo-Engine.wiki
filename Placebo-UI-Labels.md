# Placebo UI Labels
### Label
import class:
```python
from placebo.ui import Label
```
use label:
```python
myLabel = Label(
  text = 'Hello world', # label text
  x = 100, # x position
  y = 100, # y position
  width = 100, # label width
  height = 100, # label height
  font = 'verdana', # text font
  size = 20 # font size
  color = (255, 255, 255) # text color(only rgb)
  align = 'center', # text position(if width & height > 0)
  antialias = 1 # text weight
)
```
### methods
#### setText(string: text)
set label text
```python
myLabel.setText('This text is updated')
```
#### setSize(int: size)
set text size
```
myLabel.setSize(16)
```
#### setFont(string: font)
set text font
```
myLabel.setFont('arial')
```
#### setColor(tuple: color)
set text color
```
myLabel.setColor((255, 0, 0))
```
#### setPos(int: x, int: y)
set text position on x & y
```
myLabel.setPos(200, 100)
```
#### setAlign(string: align)
set text align in label
`center` or `right` default is `left`
```
myLabel.setAlign('right')
```