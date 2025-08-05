This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).

## Installation
> Note: Due to its deprecated status, Isaac Gym is incompatible with RTX50 series GPU. For a guide on bypassing this, visit the lab wiki:[Using Isaac Gym with RTX50 Series GPU](https://thu-irml.feishu.cn/wiki/IAGYwKLS5imUD3kTa9nchk9Jnpc)

Download: https://developer.nvidia.com/isaac-gym

### Trouble shooting:
* `[Error] [carb] [Plugin: libcarb.gym.plugin.so] Could not load the dynamic library from xxx/libcarb.gym.plugin.so. Error: libmem_filesys.so: cannot open shared object file: No such file or directory`. This may happen when copying isaacgym folder from one machine to another machine. It is recommended to re-download and install. (Reported by Mingrui Yu)

* `No libpython3.8.so.1.0`. Run `export  LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH` in each terminal before running programs involving isaacgym. (Reported by Mingrui Yu)

* Change `np.float` in `isaacgym/python/isaacgym/torch_utils.py` to `float`. (Reported by Mingrui Yu)

* Conflict with pinocchio. Comment the `carb_init()` in `isaacgym/python/isaacgym/gymapi.py`. It seems to be in conflict with Pinocchio. (Reported by Mingrui Yu)

## Asset

* It is recommended to use MJCF (xml) for the robot rather than URDF, since properties of actuators and self-collisions can be manually defined in MJCF.
* Isaac Gym does not support `<contact> <exclude>` in MJCF. A work-around is to set all collision geom to `contype="1" conaffinity="0"` and specify enabled contact pair by `<contact> <pair>`.
* Isaac Gym cannot properly import `<default>` attributes from nested MJCF (xml) files. Consequently, it is recommended to convert the nested MJCF files to a single self-contained mjcf file ahead. Moreover, Isaac Gym does not support actuators of `<general>`. Consequently, you may need to replace the auto-generated actuators with the original actuators (note that the `<general>` defined in `<default>` should also be replaced). (Reported by Mingrui Yu)
* Isaac Gym does not support cylinder meshes. Use capsules instead.
* It seems that Isaac Gym does not support revolute joints with ranges larger than [-2pi, 2pi]. If the joint angle is > 2pi (< -2pi), the robot will oscillate. (Reported by Mingrui Yu)
* It seems that Isaac Gym cannot do convex decomposition for object meshes loaded from mjcf files. It will always use a convex hell to represent the object mesh. A solution is to use URDF instead. (Reported by Mingrui Yu)
* When the base of the robot overlaps with the environment, the robot will be affected (small movements), even when the base is virtual (i.e. no collision geometry). As a result, it is recommended to make sure the robot base does not overlap with other bodies. (Reported by Mingrui Yu)
* It is recommended to have the same number of rigid bodies in each env. If objects in different envs have different numbers of rigid bodies, it is recommended to pad them with dummy bodies (links) in URDF.

## General
The quaternion from `self.gym.acquire_actor_root_state_tensor()` is in `(x, y, z, w)` order.

## Actors
* `self.gym.create_actor(env_ptr, asset, pose, name, group, filter, segmentationId)` , where **filter** is defined as *bitwise filter for elements in the same collisionGroup to mask off collision*. 
  * Official explaination: *it is a bit mask that lets you filter out collision between bodies. Two bodies will not collide if their collision filters have a common bit set. This value can be used to filter out self-collisons in multi-body actors or prevent certain kinds of objects in a scene from interacting physically.*
  * -1: using properties defined in robot asset file. It seems to only support self-collision defined in MJCF (i.e., URDF is not supported).
  * Otherwise: if the bitwist AND of two actors' filter is nonzero (i.e., filterA & filterB != 0), then ignore the collision between these two actors. Note that this is set to all bodies in the same actor simulatenously. Consequently, if it is set to 1, the self-collision in this actor will be disabled. (Reported by Mingrui Yu)

## Simulation

* **sim.substeps**: when `sim.substeps=2`, implausible contact forces may appear between bodies that are close but not visibly in contact. The cause is unclear. Using `sim.substeps=1` generally avoids this issue and produces reasonable results, regardless of the `dt` value.


## Set states / targets

### APIs:
* `set_actor_root_state_tensor_indexed()`
* `set_dof_position_target_tensor_indexed()`
* `set_dof_state_tensor_indexed()`

### Tips:
* **Once per sim step**: These APIs should only be called once in each low-level simulation step. If it is called multiple times, the simulation will only use the last call. 
* **Buffer size**: Make sure the last argument of each API is the size of the actor indices buffer (i.e., the third argument).

### Issues:
* **State reset**: Using `set_dof_state_tensor_indexed()` frequently in every step may cause unstable simulation (e.g., small object vibration), even when the reset actor is in another collision group. It is better to only use this API in `reset()`. (Reported by Mingrui)

## Other Issues

* Isaac Gym seems to be in conflict with Pinocchio. It will report an error when importing both Pinocchio and Isaac Gym. A solution is to comment the `carb_init()` in `isaacgym/python/isaacgym/gymapi.py`. (Reported by Mingrui Yu)



* Sometimes it cannot detect small contact forces. (Reported by Mingrui Yu)



