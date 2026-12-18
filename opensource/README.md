# 推荐开源项目

## 入门阅读

- [TurtleBot3](https://github.com/ROBOTIS-GIT/turtlebot3) 适合熟悉移动机器人模型、传感器和 ROS 2 仿真
- [TurtleBot3 Simulations](https://github.com/ROBOTIS-GIT/turtlebot3_simulations) 适合练习 Gazebo 仿真
- [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) 适合阅读定位、规划和控制算法的简化实现

## ROS 2 导航

- [Navigation2](https://github.com/ros-navigation/navigation2) ROS 2 导航框架
- [Navigation2 Tutorials](https://github.com/ros-navigation/navigation2_tutorials) 导航练习和示例
- [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) 2D 激光 SLAM
- [Cartographer ROS](https://github.com/cartographer-project/cartographer_ros) 建图和定位框架

## 仿真和机器人模型

- [Gazebo](https://github.com/gazebosim/gz-sim) 机器人仿真器
- [ros2_control](https://github.com/ros-controls/ros2_control) 控制器框架
- [diff_drive_controller](https://github.com/ros-controls/ros2_controllers) 差速轮控制器实现

## AGV 车队和调度

- [Open-RMF](https://github.com/open-rmf/rmf) 多车队机器人管理和基础设施协同
- [Open-RMF Demos](https://github.com/open-rmf/rmf_demos) 电梯、门、工作站和机器人车队协同仿真
- [openTCS](https://github.com/openTCS/opentcs) 面向 AGV 和移动机器人车队的路由、派单和调度框架
- [VDA 5050 Adapter in openTCS](https://github.com/openTCS/opentcs/tree/master/opentcs-commadapter-vda5050) 了解车队系统与车辆之间的标准化通信

## 阅读顺序

1. 先运行 TurtleBot3
2. 再阅读 PythonRobotics 中的单个算法
3. 然后运行 Nav2 官方示例
4. 最后阅读 Navigation2 和 ros2_control 的源码
5. 阅读 Open-RMF 或 openTCS，理解单车导航如何接入车队调度

