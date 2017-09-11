# Media
### Using media files
import class:
```python
from placebo.media import Sounds
```
create object class:
```python
mixer = Sounds([
  'src/bip.mp3', # path to sound
  'src/woff.mp3'
])
```
methods:
```python
# play sound
mixer.play('src/bip.mp3')
# stop sound
mixer.stop('src/bip.mp3')
# pause sound
mixer.pause('src/bip.mp3')