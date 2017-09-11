# Placebo Camera
### using camera
import class:
```python
from placebo.camera import Camera
```
create camera object:
```python
mainCamera = Camera('MainCamera')
```
add camera into scene:
```python
mainScene.add(mainCamera)
```
### using personal components into camera
```python
class CameraControllerComponent(Component):
  def update(self, object, scene, engine):
    print('camera controller cycle')

cameraControllerComponent = CameraControllerComponent('CameraController')
```
add component into camera object:
```python
mainCamera.add(cameraControllerComponent)
```
## Class Examples
Camera key controller
```python
class CameraControllerComponent(Component):
  def update(self, obj, scene, engine):
    if engine.keyboard.code[276]:
      obj.move(5)
    elif engine.keyboard.code[275]:
      obj.move(-5)
    if engine.keyboard.code[273]:
      obj.move(0, 3)
    elif engine.keyboard.code[274]:
      obj.move(0, -3)

cameraObject = Camera('Camera')
cameraObject.add(CameraControllerComponent('Camera Controller'))

mainScene.add(cameraObject)
app.add(mainScene)
```
