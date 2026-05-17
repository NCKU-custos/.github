# Custos

Open-source drone software stack. ROS2 + Pixhawk, designed for outdoor autonomy.

## Where to start

→ **[`custos-bringup`](https://github.com/NCKU-custos/custos-bringup)** is the entry point. Clone it, run `vcs import < ros2.repos`, and you have the whole workspace.

## The repos

| Repo | Role |
|---|---|
| [`custos-bringup`](https://github.com/NCKU-custos/custos-bringup) | Launch composition, `ros2.repos` manifest, devcontainer, ADRs |
| [`custos-interfaces`](https://github.com/NCKU-custos/custos-interfaces) | ROS2 msg/srv/action definitions (the wire contract) |
| [`custos-infra`](https://github.com/NCKU-custos/custos-infra) | Reusable CI workflows, Docker bases, lint configs |
| [`custos-perception`](https://github.com/NCKU-custos/custos-perception) | Vision pipelines and sensor fusion |
| [`custos-control`](https://github.com/NCKU-custos/custos-control) | Pixhawk bridge and mission management |
| [`custos-navigation`](https://github.com/NCKU-custos/custos-navigation) | SLAM/VIO and planning |
| [`custos-simulation`](https://github.com/NCKU-custos/custos-simulation) | Gazebo worlds, Isaac scenes, drone URDF/SDF |
| [`custos-hardware`](https://github.com/NCKU-custos/custos-hardware) | Generic Pixhawk params, calibration procedures, airframe templates |

## License

Apache License 2.0 across all public repos.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). Conventional Commits + DCO sign-off required.
