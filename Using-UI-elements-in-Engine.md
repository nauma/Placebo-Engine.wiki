```python
from placebo.engine import init, Engine, Scene, Object, Component
from placebo.ui import Label

init()

class ObjectComponent(Component):
  def init(self, object, scene, engine):
    # create object
    self.text = Label('Hello', 100, 100, color=(0,0,0))

  def update(self, object, scene, engine):
    # render element
    self.text.render(engine)

app = Engine('Test')
app.goTo('main')

mainScene = Scene('main')
textObject = Object('text')
textObject.add(ObjectComponent('text'))
mainScene.add(textObject)

app.add(mainScene)
app.start()
```