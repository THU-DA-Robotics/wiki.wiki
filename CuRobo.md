This page contains 
* things not well described in the official document.
* issues/problems we met (and solutions).

## General
* **Joint order**: When passing joint positions/velocities/... into curobo APIs, ensure that the data follows curobo's internal joint order. You can check this order via `robot_cfg.kinematics.kinematics_config.joint_names`. For example, when creating a state variable via `JointState.from_position(joint_pos, joint_names)`, even though `joint_names` is explicitly provided, `joint_pos` must already be arranged according to curobo's joint order. This behavior seems counterintuitive, but it is required for correct execution.  (Reported by Mingrui)

## Motion Generation

### World Collision

* **Clear cache**: When calling `motion_gen.clear_world_cache()`, an error may appear:
    ```
    curobo/src/curobo/geom/sdf/world_mesh.py", line 626, in <listcomp>
        [None for _ in range(self.cache["mesh"])] for _ in range(self.n_envs)
    TypeError: 'NoneType' object is not subscriptable
    ```
    You can fix this issue by modifying the curobo's source code: 
    ```
    def clear_cache(self):
        self._wp_mesh_cache = {}
        if self._mesh_tensor_list is not None:
            self._mesh_tensor_list[2][:] = 0
        if self._env_n_mesh is not None:
            self._env_n_mesh[:] = 0
        if self._env_mesh_names is not None:
            for i in range(self.n_envs):
                for j in range(len(self._env_mesh_names)):
                    self._env_mesh_names[i][j] = None
        super().clear_cache()
    ```
    [Reference](https://github.com/NVlabs/curobo/issues/263#issuecomment-2113736187) (Reported by Mingrui Yu)
