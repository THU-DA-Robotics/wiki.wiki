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

## Other Issues

* API ```mj_applyFT``` applies spatial force/torque to a specific body, and is the combination of multiplying force/torque by ```mj_jac``` and setting ```mjData.qfrc_applied``` with the results. Among the parameters, force[3], torque[3], point[3] are all in global corrdinates (NOTE: not relative to the link frame, although point is assumed to be fixed on that link). Do not call mj_applyFT multiple times without clearing mjData.qfrc_applied, since the applied force/torque would accumulate. (Reported by Yongpeng Jiang)