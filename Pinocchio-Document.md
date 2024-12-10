# Pinocchio

This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).

[Cheat Sheet](https://github.com/stack-of-tasks/pinocchio/blob/master/doc/pinocchio_cheat_sheet.pdf)

## Installation
* It seems that the python interface of Pinocchio cannot be properly installed via conda in python=3.8.10. Python=3.9 is OK.

## Model
Frame name to frame Id:
```
frameId = model.getFrameId("name")
```

Joint lower/upper bound:
```
model.lowerPositionLimit
model.upperPositionLimit
```

Add a frame on runtime [doc](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/structpinocchio_1_1ModelTpl.html#af6fe9ef6504df5a34eb85918a9fb5544):
```
model.addFrame(pin.Frame())
data = model.createData() # need to recreate the Data, otherwise the new frame will not appear in data.oMf.
```



## Data
* data.oMi[joint_id].translation: translation vector.
* data.oMi[joint_id].rotation: rotation matrix.

## Kinematics
```framesForwardKinematics()``` will call ```forwardKinematics()``` first.

## Jacobian
ref_frame: WORLD / LOCAL / LOCAL_WORLD_ALIGNED, [Doc](https://docs.ros.org/en/kinetic/api/pinocchio/html/group__pinocchio__multibody.html#gab91d26fac715585408fa359aaf30f82f).
According to the issues in Pinocchio Repo, it seems that LOCAL refers to the Body Jacobian and LOCAL_WORLD_ALIGNED refers to the Space Jacobian. The definition of Body/Space Jacobian can be found in the book *Modern Robotics ...*. The Space Jacobian is what we usually use.

computeJointJacobians(): This function computes also the forwardKinematics of the model.

### Compute Jacobian of an arbitary point
The current solution is to add a new frame, then call the API to calculate the Jacobian of this frame. [Ref](https://github.com/stack-of-tasks/pinocchio/issues/1515)


