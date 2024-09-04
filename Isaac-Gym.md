This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).

## Meshes
* Isaac Gym does not support cylinder meshes. Use capsules instead.

## Simulation
* `set_actor_root_state_tensor_indexed()` should only be called once in each step. If it is called multiple times, the simulation will only use the last call.


## Other Issues

* It seems that Isaac Gym does not support revolute joints with ranges larger than [-2pi, 2pi]. If the joint angle is > 2pi (< -2pi), the robot will oscillate. (Reported by Mingrui Yu)

* Isaac Gym seems to be in conflict with Pinocchio. It will report an error when importing both Pinocchio and Isaac Gym. A solution is to comment the `carb_init()` in `isaacgym/python/isaacgym/gymapi.py`. (Reported by Mingrui Yu)

* It seems that Isaac Gym cannot do convex decomposition for object meshes loaded from mjcf files. It will always use a convex hell to represent the object mesh. A solution is to use URDF instead. (Reported by Mingrui Yu)

* Sometimes it cannot detect small contact forces. (Reported by Mingrui Yu)

* When the base of the robot overlaps with the environment, the robot will be affected (small movements), even when the base is virtual (i.e. no collision geometry). (Reported by Mingrui Yu)

