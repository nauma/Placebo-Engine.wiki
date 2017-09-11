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
#### setText
set label text
```python
myLabel.setText('This text is updated')
```
#### setSize
set text size
```
myLabel.setSize(16)
```
#### setFont
set text font
```
myLabel.setFont('arial')
```
#### setColor
set text color
```
myLabel.setColor((255, 0, 0))
```
#### setPos
set text position on x & y
```
myLabel.setPos(200, 100)
```
#### setAlign
set text align in label
`center` or `right` default is `left`
```
myLabel.setAlign('right')
```