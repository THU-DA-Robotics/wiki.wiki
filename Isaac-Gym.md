This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).


## Issues

* It seems that isaac gym does not support revolute joints with ranges larger than [-2pi, 2pi]. If the joint angle is > 2pi (< -2pi), the robot will oscillate. (Added by Mingrui Yu)

* Isaac gym seems to conflict with Pinocchio. It will report an error when importing both Pinocchio and Isaac gym. A solution is to comment the `carb_init()` in `isaacgym/python/isaacgym/gymapi.py`.

