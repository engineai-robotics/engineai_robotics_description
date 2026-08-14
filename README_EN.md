# EngineAI Robot Description Files
EN | [CN](README.md)

This repository contains EngineAI robot model description files, including URDF files, MuJoCo XML files, meshes, and other resources. Each robot model has its own directory.

> The `pm01_edu`, `t800`, and `t800pro` models in this repository have not yet been synchronized with [engineai_rl_lab](https://github.com/engineai-robotics/engineai_rl_lab) or [engineai_robotics_native_sdk](https://github.com/engineai-robotics/engineai_robotics_native_sdk).

## Directory Structure

Each robot directory typically contains the following:

- `urdf/`: Robot description files in URDF format.
- `xml/`: MuJoCo XML description files and related component files.
- `meshes/`: Model geometry resources.
- `texture/`: Texture resources, if required by the version.
- `usd/`: Description files for Isaac Lab, if required by the version.

## Robot Models

### PM01

| Version | Directory | URDF | XML | USD | camera_link/lidar_link | Description |
| --- | --- | --- | --- | --- | --- | --- |
| v2 | [pm01_edu](pm01_edu) | ✓ | ✗ | ✗ | ✓ | PM01 Edu robot description files. |
| v1 | [pm01_lidar](pm01_lidar) | ✓ | ✗ | ✗ | ✓ | PM01 navigation model description files. |

### T800

| Version | Directory | URDF | XML | USD | camera_link/lidar_link | Description |
| --- | --- | --- | --- | --- | --- | --- |
| v1.1 | [t800](t800) | ✓ | ✗ | ✗ | ✓ | Description files for the T800 robot series. |

### T800 Pro

| Version | Directory | URDF | XML | USD | camera_link/lidar_link | Description |
| --- | --- | --- | --- | --- | --- | --- |
| v1.1 | [t800pro_25dof](t800pro/t800pro_25dof) | ✓ | ✗ | ✓ | ✗ | 25-DOF model with the finger and wrist joints set to fixed, aligning the T800 Pro joint configuration with that of the T800. |
| v1.2 | [t800pro_43dof](t800pro/t800pro_43dof) | ✓ | ✗ | ✗ | ✓ | 43-DOF model that includes finger and wrist joints. |
