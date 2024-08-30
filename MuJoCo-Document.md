# MuJoCo

This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).

## Physics
### Change the position of a site
Set ```model.site_pos``` instead of ```mjData.site_xpos```. ```mjData``` is all about non persistent stuff and gets overwritten at every ```mj_step```. [Ref](https://github.com/google-deepmind/mujoco/issues/709)

## Viewer

### Adjust the view angle of the viewer's camera
```
# in python script
viewer = mujoco.viewer.launch_passive(model, data)
viewer.cam.distance =
viewer.cam.azimuth / distance / elevation / ...
```
Changing the setting in the xml file seems not work.