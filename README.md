# EngineAI 机器人描述文件
[EN](README_EN.md)|CN

本仓库用于管理 EngineAI 机器人模型描述文件，主要包含 URDF、MuJoCo XML、mesh 等资源。各机器人按型号建立独立目录。

> 该模型仓库下的pm01_edu、t800、t800pro暂未同步更新到[engineai_rl_lab](https://github.com/engineai-robotics/engineai_rl_lab)、[engineai_robotics_native_sdk](https://github.com/engineai-robotics/engineai_robotics_native_sdk)
## 目录说明

每个机器人目录通常包含以下内容：

- `urdf/`：机器人 URDF 描述文件。
- `xml/`：MuJoCo XML 描述文件及相关拆分文件。
- `meshes/`：模型几何资源。
- `texture/`：贴图资源，如该版本需要。
- `usd/`：isaaclab使用的描述文件，如该版本需要。

## 机器人列表
### PM01

| 版本 | 目录 | URDF | XML | USD |camera_link/lidar_link| 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| v2 | [pm01_edu](pm01_edu) | ✓ | ✗ | ✗ | ✓ | PM01 Edu 机器人描述文件 |
| v1 | [pm01_lidar](pm01_lidar) | ✓ | ✗ | ✗ | ✓ | PM01导航版机器人描述文件 |

### T800

| 版本 | 目录 | URDF | XML | USD |camera_link/lidar_link| 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| v1.1 | [t800](t800) | ✓ | ✗ | ✗ | ✓ | T800 系列机器人描述文件。 |

### T800_Parallel
| 版本 | 目录 | URDF | XML | USD |camera_link/lidar_link| 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| v1.0 | [t800_parallel](t800_parallel) | ✗ | ✓ | ✗ | ✗ | T800并联脚踝机器人描述文件。 |

### T800 Pro

| 版本 | 目录 | URDF | XML | USD |camera_link/lidar_link| 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| v1.1 | [t800pro_25dof](t800pro/t800pro_25dof) | ✓ | ✗ | ✓ | ✗ | 25自由度模型，将手指和手腕关节设置为 fixed，使 T800 Pro 与 T800 关节对应。 |
| v1.2 | [t800pro_43dof](t800pro/t800pro_43dof) | ✓ | ✗ | ✗ | ✓ | 43自由度模型，包含手指和手腕关节 |
