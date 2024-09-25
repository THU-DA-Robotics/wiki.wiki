# MuJoCo

This page contains 
* things not well described in the official document.
* things that are important but hard to notice in the official document.
* issues/problems we met (and solutions).

## Basics
### 3d Transforms
* ```mjcf``` and ```urdf``` use different default values for ```joint/axis```. ```mjcf``` uses ```[0, 0, 1]``` while ```urdf``` uses ```[1, 0, 0]```.
* quaternions are in ```w, x, y, z``` order.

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

### Confusing APIs / Confusing Docs

* API ```mj_applyFT``` applies spatial force/torque to a specific body, and is the combination of multiplying force/torque by ```mj_jac``` and setting ```mjData.qfrc_applied``` with the results. Among the parameters, force[3], torque[3], point[3] are all in global corrdinates (NOTE: not relative to the link frame, although point is assumed to be fixed on that link). Do not call mj_applyFT multiple times without clearing mjData.qfrc_applied, since the applied force/torque would accumulate. (Reported by Yongpeng Jiang)

* The tag ```body/euler``` follows ```XYZ``` intrinsic euler actually. (Reported by Yongpeng Jiang)

### Common Bugs

* You may encounter stack overflow when simulating too many bodies simultaneously. You can adjust the size of memory allocation to address this issue. Read more about ```size/njmax``` and ```size/nstack``` in the ```XML Reference```. (Reported by Yongpeng Jiang)

### Inconveniences (Limitations)

* Mujoco is not well suited for visualization (much worse than RViz). You can only use built-in types for visualization (i.e., contact points/forces, joints, frames and so on) and specify the hyper-parameters like sizes in the xml. You can not visualize anything not included in the xml (which you can visualize from topics in ROS ar run-time).