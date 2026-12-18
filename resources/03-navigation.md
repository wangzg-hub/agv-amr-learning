# 阶段三，定位建图和导航

## 官方资料和项目

- [Navigation2](https://github.com/ros-navigation/navigation2)
- [Nav2 Documentation](https://docs.nav2.org/)
- [Nav2 Tutorials](https://github.com/ros-navigation/navigation2_tutorials)
- [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)
- [Cartographer ROS](https://github.com/cartographer-project/cartographer_ros)
- [Gazebo ROS 2 Integration](https://gazebosim.org/docs/latest/ros2_interop/)

## 学习顺序

1. 先跑通现成机器人仿真
2. 再理解地图、TF 和里程计
3. 完成 SLAM 建图
4. 保存地图并使用 AMCL 定位
5. 使用 Nav2 设置目标点
6. 修改 Costmap 和控制器参数
7. 添加动态障碍物并分析失败情况

## 需要记录的指标

- 到达目标点的成功率
- 平均导航时间
- 最小障碍物距离
- 定位漂移
- 重规划次数
- 机器人卡死后的恢复时间

