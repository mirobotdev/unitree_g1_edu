# unitree_g1_edu

Unitree G1 EDU humanoid open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

This repository brings Unitree Robotics' publicly released code for the **Unitree G1** humanoid together in one place: SDKs, ROS 2, simulation, reinforcement learning, teleoperation, imitation learning, dexterous hands and AI models. It keeps everything in sync with the original repositories and is the base that ROKO integrates with.

> All code under `upstream/` is © Unitree Robotics (HangZhou YuShu Technology Co., Ltd) and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Which robots this is for

Unitree only opens its SDK ("secondary development") on the **G1 EDU** editions, so this code runs on the **G1 EDU** in its 23-DoF and 29-DoF configurations. It does **not** run on the standard (non-EDU) G1.

Some components also cover the **G1-D** variant (`example/g1/g1d` in unitree_sdk2, `g1_d_description` in unitree_ros).

## Getting the code

This repository links many large projects. Cloning everything recursively downloads several gigabytes, so most users should clone the main repo and then fetch only what they need:

```bash
git clone https://github.com/mirobotdev/unitree_g1_edu.git
cd unitree_g1_edu
# e.g. simulation + RL + teleoperation:
git submodule update --init --recursive upstream/unitree_mujoco upstream/unitree_rl_gym upstream/xr_teleoperate
```

To get everything:

```bash
git clone --recurse-submodules https://github.com/mirobotdev/unitree_g1_edu.git
```

`unitree_model`, `unitree_lerobot` and `uni_calib` store some files in Git LFS. Install [Git LFS](https://git-lfs.com) (`git lfs install`) before cloning if you need them.

## What's inside

### Core SDK and ROS 2

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_sdk2` | Official C++ SDK: G1 high- and low-level control, audio, Dex3 hand, G1-D examples (`example/g1`) | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_sdk2_python` | Python interface for unitree_sdk2, with G1 examples | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_ros2` | ROS 2 messages (`unitree_hg`) and G1 examples over DDS | BSD-3-Clause | Copied (subtree) |

### Simulation and reinforcement learning

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_rl_lab` | RL on Isaac Lab, with G1 23/29-DoF training and deployment | Apache-2.0 | Copied (subtree) |
| `upstream/unitree_rl_gym` | RL on Isaac Gym, with G1 task and sim-to-real deployment | BSD-3-Clause | Linked (submodule) |
| `upstream/unitree_rl_mjlab` | RL on MuJoCo, with G1 tasks | Apache-2.0 | Linked (submodule) |
| `upstream/unitree_mujoco` | MuJoCo simulator that runs the same SDK code as the real robot (`unitree_robots/g1`) | BSD-3-Clause | Linked (submodule) |
| `upstream/unitree_sim_isaaclab` | Isaac Lab simulation of G1 manipulation tasks, for data collection and testing | Apache-2.0 | Linked (submodule) |

### Robot models

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_model` | Unitree robot models (USD), including G1 | BSD-3-Clause | Linked (submodule; Git LFS) |
| `upstream/unitree_ros` | ROS 1 descriptions: `g1_description`, `g1_d_description`, `g1_with_brainco_hand` (URDF, meshes) | BSD-3-Clause | Linked (submodule; ~1.4 GB) |

### Teleoperation and imitation learning

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/xr_teleoperate` | Teleoperate the G1 with Apple Vision Pro, PICO or Meta Quest | Apache-2.0 | Linked (submodule) |
| `upstream/unitree_lerobot` | Collect data and train imitation-learning policies with LeRobot | Apache-2.0 | Linked (submodule; Git LFS) |
| `upstream/kinect_teleoperate` | Teleoperate the H1/G1 with an Azure Kinect DK camera | BSD-3-Clause | Linked (submodule) |

### Hands and grippers

| Folder | Hand | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_sdk2` (`example/g1/dex3`) | Unitree Dex3-1 | BSD-3-Clause | Copied (part of unitree_sdk2) |
| `upstream/dex1_1_service` | Unitree Dex1-1 gripper | BSD-3-Clause | Copied (subtree) |
| `upstream/dfx_inspire_service` | Inspire RH56DFX hand | BSD-3-Clause | Copied (subtree) |
| `upstream/brainco_hand_service` | BrainCo Revo2 hand | Not yet declared upstream | Linked only (submodule) |
| `upstream/linker_hand_service` | Linker hand | Not yet declared upstream | Linked only (submodule) |

### AI models

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unifolm-wla` | UnifoLM-WLA-1.0: Unitree's 6B-parameter humanoid foundation model, with fine-tuning code and a G1 action server | Apache-2.0 | Copied (subtree) |
| `upstream/unifolm-vla` | UnifoLM-VLA-0: vision-language-action framework, trained on G1 datasets | Not yet declared upstream | Linked only (submodule) |

Unitree's **UnifoLM world-model-action** project is deliberately **not included**: it is licensed CC BY-NC-SA 4.0 (non-commercial only). See it at https://github.com/unitreerobotics/unifolm-world-model-action.

### Tools and apps

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/uni_calib` | Head-camera calibration for G1 (and G1-D) | Apache-2.0 | Linked (submodule; Git LFS) |
| `upstream/unitree-app-templates` | Unitree App Store templates, including G1 motion demos | BSD-3-Clause | Linked (submodule) |
| `roko/` | MiRobot's ROKO integration for the G1 EDU | Apache-2.0 | MiRobot code |

`platform.yaml` is the machine-readable version of these tables that ROKO reads.

## Requirements (from Unitree's documentation)

- Ubuntu 20.04 or 22.04, x86_64 or aarch64 (the G1 EDU's onboard computer is aarch64)
- ROS 2 Humble (recommended) or Foxy, with Cyclone DDS
- A wired Ethernet connection to the robot for SDK and ROS 2 control
- Individual projects (Isaac Lab, Isaac Gym, XR teleoperation, LeRobot) have their own requirements; see each folder's README

## Keeping in sync with Unitree

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Unitree's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Unitree code are offered back to Unitree as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Unitree", "G1", "Dex3-1" and "Dex1-1" belong to HangZhou YuShu Technology Co., Ltd. Other hand names belong to their makers. The Apache licence grants no trademark rights.
