# MuJoCo

## Viewer

### Adjust the view angle of the viewer's camera
```
# in python script
viewer = mujoco.viewer.launch_passive(model, data)
viewer.cam.distance =
viewer.cam.azimuth / distance / elevation / ...
```
Changing the setting in the xml file seems not work.