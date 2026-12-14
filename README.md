# FiveAges W2 Description

轮式人形 W2 的 URDF / ros2_control 描述包。模型在 **`xacro/`**；底盘 / 躯干 / 头部在 [`fiveages_w2_common_description`](../fiveages_w2_common_description/README.md)；双臂与末端复用 [`m6_ccs_description`](../../manipulator/Tianji/m6_ccs_description/README.md)（`M6_CCS` 臂、`eefs.xacro`、共享 ros2_control 宏）。

```bash
cd ~/ros2_ws && colcon build --packages-up-to fiveages_w2_description --symlink-install
source install/setup.bash
```

![FiveAges W2](.images/fiveages_w2.png)

## 1. 可视化与 Launch

| 场景 | 入口 | 示例 |
|------|------|------|
| 全身 RViz | `humanoid.launch.py` | `… robot:=fiveages_w2 collider:=simple` |
| 带末端 | 同上 + `type:=<key>` | `… type:=erg32`（键名见 [m6_ccs §2](../../manipulator/Tianji/m6_ccs_description/README.md#2-末端执行器)） |
| 左右不同末端 | `left_type` / `right_type` | `left_type:=rg75 right_type:=linkerhand_o7` |
| 部件调试 | `component.launch.py` | `… type:=lp02_336_camera` |
| 全身 WBC（mock） | `ocs2_arm_controller full_body.launch.py` | 默认 `hardware:=mock_components` |
| 分体控制（mock） | `split_body.launch.py` | 腰 / 头 / 臂独立控制器 |
| 仅腰体 | `basic_joint_controller demo.launch.py` | `robot:=fiveages_w2` |
| Isaac | 上述 launch + `hardware:=isaac` | Topic 桥接仿真 |
| 导航（仿真） | `navigation_isaac_gt.launch.py` | 见 [§6](#6-导航) |

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2 collider:=simple type:=erg32
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2 collider:=simple type:=rg75
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2 chassis:=linkhou_s2_v2 variant:=white
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2 type:=erg32
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2 type:=erg32
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2 type:=linkerhand_o7
```

## 2. 末端执行器

`type` / `left_type` / `right_type` 与 m6_ccs **完全相同**（解析：`m6_ccs_description/xacro/eef_type_resolver.xacro`）。

真机驱动方式、支持矩阵、CAN 限制等详见 **[m6_ccs README §2](../../manipulator/Tianji/m6_ccs_description/README.md#2-末端执行器)**，此处不重复。

W2 特有：`hardware:=real` 时臂走 Marvin + `juxie_body`（腰头 CAN）；外接 `usb` / `usb_can` 末端逻辑与 m6_ccs 共用 `external_ee_systems`。

DH-3-7 使用 `type:=dh_3_7`，或分别设置 `left_type` / `right_type`。真机末端仅支持 `usb` / `usb_rs485`，串口和从站号配置见 [DH-3-7 配置说明](../../../robot-descriptions-common/gripper/dh_description/README.md#5-robot-integration)。

## 3. 平台与模型

| 层级 | 包 / xacro | 说明 |
|------|------------|------|
| 底盘 | `fiveages_w2_common` `linkhou_s2` | launch：`chassis:=linkhou_s2`（默认）/ `linkhou_s2_v2` / `linkhou_s2_sinopec`；`chassis:=linkhou_s2_v2 variant:=white` 用白色壳/电池 |
| 躯干 / 头 | `fiveages_w2_common` `body.xacro` / `head.xacro` | OEM 外观：`variant:=sinopec`；白色：`variant:=white` |
| 双臂 | `m6_ccs` `M6_CCS` | 默认 `skin:=fiveages_w2`；`variant:=white` 时改用 M6-CCS 原色（`skin:=default`）；碰撞与 m6 共用 `link*.glb` |
| 末端 | `m6_ccs` `eefs.xacro` | 与 m6_ccs 一致 |

规划 URDF 默认冻结底盘轮关节与末端主动关节（`chassis_joints_movable:=false`、`eef_fixed_joints` 由 launch 设置）。

## 4. ros2_control 架构

真机拆为 **两个 system**；仿真合并为一个：

| 模式 | System | 硬件插件 |
|------|--------|----------|
| 真机 | `M6_CCS_System` | `marvin_ros2_control`（双臂 + 夹爪/手） |
| 真机 | `juxie_body` | `juxie_ros2_control`（`body_joint1~4`、`head_joint1~2`） |
| 真机 | 外接末端 *\_system | `modbus_ros2_control` / `can_ros2_control`（按 drive type） |
| 仿真 | `fiveages_w2_system` | mock / gz / isaac（[`robot_common_launch` simulation_hardware](../../common/robot_common_launch/xacro/ros2_control/simulation_hardware.xacro)） |

手臂侧宏均来自 [m6_ccs §5](../../manipulator/Tianji/m6_ccs_description/README.md#5-ros2_control-共享宏)：`dual_arm_ee_block`、`marvin_hardware_block`、`external_ee_systems` 等。本包 `xacro/ros2_control/robot.xacro` 仅为薄封装。

控制器配置：`config/ros2_control/common.yaml`（`ocs2_wbc_controller` 全身、`ocs2_arm_controller` 双臂、`body_joint_controller` / `head_joint_controller` 等）。

### 柔顺控制参数：`config/ros2_control/compliance.yaml`

`COMPLIANCE`（`fsm_command=5`）的参数单独放在 `compliance.yaml`，由
[`robot_common_launch`](../../common/robot_common_launch/README.md) 在配置链里
`common.yaml` 之后、主配置之前叠加，优先级 **`common` < `compliance` < 主配置**。

**为什么不写进 `common.yaml`**：柔顺参数有 70 多个，而 `common.yaml` 是所有机型共用的。
拆开后只有需要力控的机型放一份；其余机型没有这个文件，加载逻辑自动跳过，行为不变。

文件按控制器分成两段（`ocs2_arm_controller:` / `ocs2_wbc_controller:`），分体段是全身段的
子集且取值相同，只有腰部相关项是全身独有。**文件本身写满了调参注释**（每个参数的由来、
实测数据、失效条件），是这套参数的第一手说明，动参数前建议先读对应注释。几条特别容易踩的：

- `compliance_hybrid_pos_stiffness` 写的值不等于真正生效的增益，会被
  `K_eff = min(K/(1+D), 2π·bw·ratio, 0.5/(delay+滤波延迟))` 砍到约 1/3；
- `compliance_servo_max_lead_lin` 必须 ≥ 0.0012 才放行 1 cm/s 的接近速度，否则
  `servoApproachVelocity` 会把速度重新压回 ~2.5 mm/s —— 改 `approach_vel` 看不到变化
  就是这个原因；
- 位控轴的 `compliance_hybrid_pos_damping` / `_pos_ki` / `_pos_ki_max` 在当前配置下失效
  （D=0、ki=0），已删除。

### 力传感器：`left_ft_broadcaster` / `right_ft_broadcaster`

`common.yaml` 注册两个 `force_torque_sensor_broadcaster`，把 URDF 里 `left_ft_sensor` /
`right_ft_sensor` 的 state interface 发布为 `WrenchStamped`（默认话题
`/left_ft_broadcaster/wrench`、`/right_ft_broadcaster/wrench`）。

- URDF 未声明传感器时（launch 没传 `left_ft` / `right_ft`）broadcaster 保持 inactive，
  不影响其它控制器。
- 真机侧在 `xacro/ros2_control/robot.xacro` 里由 `<xacro:marvin_ft_sensor_interfaces/>`
  把传感器接口挂进 `M6_CCS_System`。
- `frame_id` 用 `left_tcp` / `right_tcp` 而不是 `*_eef`：KWR75 装在腕部/TCP，`*_eef`
  可能是夹爪尖端，力矩的力臂原点不对，会污染负载辨识的重力/质心估计。

### `ocs2_wbc_controller` 需要读 `velocity` 状态

`ocs2_wbc_controller` 的 `state_interfaces` 除 `position` 外还申请了 `velocity`。
**它是只读状态，不是 command interface**：命令侧仍是纯 CSP（只写 `position`），否则
`ControlMode` 会判成 `MIX`。

加它的原因：`compliance_waist_ff_*`（腰部实测速度前馈）要读腰关节实测速度，缺了这个接口
会**静默失效**（只打一条 5 秒节流的 WARN）。20 个关节在 xacro 里都无条件导出 velocity
状态接口，所以加上不会导致激活失败。

### RViz 面板

`config/rviz/fullbody.rviz` / `splitbody.rviz` 里加入了：

- `arms_rviz_control_plugin/ComplianceForcePanel` —— 力控参数、零力校准、轨迹规划页；
- `MarkerArray` 显示 `/compliance_path_markers`，用于预览将要下发的路径。

`config/ocs2/fixed_base.info` 的 `modeSequence` 必须写结构化条目
`{ bodyMode, headMode }`；旧写法 `"[0] HM_..."` 会被
`ocs2_wheel_humanoid::loadHumanoidModeSchedule()` 拒绝
（`must be a structured entry with bodyMode and headMode`）。

## 5. 真机部署

```bash
colcon build --packages-up-to marvin_ros2_control modbus_ros2_control can_ros2_control juxie_ros2_control --symlink-install
source install/setup.bash

# 仅腰体（无臂）
ros2 launch basic_joint_controller demo.launch.py robot:=fiveages_w2 hardware:=real enable_head:=false

# 全身真机 + 末端（示例：夹爪 / 外接手）
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2 hardware:=real type:=ag2f90_c
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2 hardware:=real type:=erg32
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2 hardware:=real type:=linkerhand_o7 \
  left_ee_drive_type:=usb right_ee_drive_type:=usb
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2 hardware:=real type:=inspire_f2 \
  left_ee_drive_type:=usb_can right_ee_drive_type:=usb_can
```

`robot.local.yaml` 片段（`hardware:` 在 `hardware:=real` 时注入 xacro）：

```yaml
defaults:
  end_effectors:
    type: ag2f90_c
  ft:
    left: kwr75_485
    right: none
  tcp_offset:
    xyz: "0 0 0"
    rpy: "0 0 0"              # radians; e.g. "0 0 ${PI/2}"
hardware:
  device_ip: 192.168.1.190
  arm_ctrl_mode: position
  max_joint_speed: 50
  max_joint_acceleration: 30
  body_can_interface: can0
  usb_left_port: /dev/ttyUSB0
  usb_right_port: /dev/ttyUSB2
  left_ee_can_interface: can0
  right_ee_can_interface: can1
  left_read_tactile: "false"
  right_read_tactile: "false"
  left_ee_drive_type: marvin
  right_ee_drive_type: marvin
```

Launch 可覆盖：`ft:=…`、`tcp_offset_rpy:=…`、`hardware_device_ip:=…`、`hardware_max_joint_speed:=…`、`hardware_body_can_interface:=…`、`hardware_usb_left_port:=…`、`hardware_left_ee_can_interface:=…`、`hardware_left_read_tactile:=true`、`hardware_left_ee_drive_type:=usb_can` 等（规则同 m6_ccs）。

### 分体控制常用话题（`split_body`）

```bash
# 头
ros2 topic pub /head_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.0, 0.5]}"
# 腰（仅 split_body）
ros2 topic pub /body_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray \
  "{data: [1.014, -2.249, -1.233, 0.0]}"
# 双臂（14 维）
ros2 topic pub /ocs2_arm_controller/target_joint_position std_msgs/msg/Float64MultiArray \
  "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"

# HOME 关节软参考（加载 m6_ccs task.info；HOLD 预置，进 OCS2 生效）
ros2 param set /ocs2_arm_controller home_joint_reference_id 2
```

## 6. 导航

点云话题：`/fl_lidar/point_cloud`、`/rr_lidar/point_cloud`（见 `config/nav2/nav2_params_isaac_gt.yaml`）。

本包 `config/navigation.yaml` 将地图 / Nav2 指向 `fiveages_w2_common_description`：

```yaml
map_config_package: fiveages_w2_common_description
nav_config_package: fiveages_w2_common_description
```

```bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w2
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w2 map:=siemens_task2
ros2 launch robot_common_launch navigation_isaac_gt.launch.py \
  robot:=fiveages_w2 map:=warehouse_multiple_shelfs nav2_profile:=map_only
```

地图与 Nav2 文件：`fiveages_w2_common_description/config/maps/`、`config/nav2/`。工作区 `quick_start.sh` 可扫描可用地图。详见 [fa-w2-components README](../fa-w2-components/README.md)。
