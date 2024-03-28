# Pinocchio

[Cheat Sheet](https://github.com/stack-of-tasks/pinocchio/blob/master/doc/pinocchio_cheat_sheet.pdf)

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

## Data
* data.oMi[joint_id].translation: translation vector.
* data.oMi[joint_id].rotation: rotation matrix.

## Kinematics
```framesForwardKinematics()``` will call ```forwardKinematics()``` first.

## Jacobian
ref_frame: WORLD / LOCAL / LOCAL_WORLD_ALIGNED, [Doc](https://docs.ros.org/en/kinetic/api/pinocchio/html/group__pinocchio__multibody.html#gab91d26fac715585408fa359aaf30f82f).
According to the issues in Pinocchio Repo, it seems that LOCAL refers to the Body Jacobian and LOCAL_WORLD_ALIGNED refers to the Space Jacobian. The definition of Body/Space Jacobian can be found in the book *Modern Robotics ...*. The Space Jacobian is what we usually use.

computeJointJacobians(): This function computes also the forwardKinematics of the model.


