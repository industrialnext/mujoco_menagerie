# Changelog

## 2026-02-23

- Initial release: Flexiv Rizon 4S (7-DOF, compact wrist variant).
- Converted from official Flexiv URDF (`flexiv_description` ROS2 package, v1.8.0).
- Kinematic chain validated via MuJoCo URDF compiler.
- Inertial parameters from Flexiv URDF (approximated dynamics per Flexiv documentation).
- Visual meshes: OBJ format. Collision meshes: STL convex hulls.
- Position actuators with kp/kv tuned proportional to joint effort limits.
