# CLAUDE.md

## What this is

UniLace: Unity simulation environment for **"Benchmarking and Simulating Bimanual Robot Shoe Lacing"**
(H. Luo, Y. Demiris, IEEE RA-L 2024). A YuMi bimanual robot laces a scanned shoe (Obi Rope shoelace +
Obi Softbody eyestays) in Unity 2022.3.22f1; ROS Noetic talks to Unity through ROS-TCP-Connector/Endpoint.
Three prebuilt Linux players (IL2CPP) are distributed separately (OneDrive `Build.zip`, ~235 MB):

- `Demo` — scripted aglet motion through all eyelets (no robot control), ends with "Finished" and branch lengths.
- `UniLaceLive` — live ROS system (joint-trajectory controllers, RGB-D cameras, ground-truth JSON); the
  paper's baseline (`robot_sl`, separate repo) is run against it.
- `UniLaceGym` — same scene wrapped in `unity_step` / `unity_reset` services and a gymnasium env.

The Unity project sources (C#) are in `UniLace/Assets/Scripts` but rebuilding needs the Unity editor and the
paid Obi Rope / Obi Softbody assets; the replication only uses the prebuilt players.

## Layout

- `catkin_ws/src/uni_lace/uni_lace` — Python: `uni_lace_ros_wrapper.py` (starts roscore + ROS-TCP endpoint,
  param service `unilace_param_service`), `uni_lace_gym_env.py`, `uni_lace_live.py`, launch files.
- `catkin_ws/src/uni_lace/uni_lace_msgs` — service definitions; `robot_driver_unity` — joint_trajectory_action
  servers bridging MoveIt to the Unity controllers.
- `user_gym_policy/` — `uni_lace_demo.py`, `uni_lace_gym_simple_policy.py`, `param_demo.yaml`, `param_gym.yaml`.
- `param_live.yaml` — parameters for UniLaceLive (rope, solver, cameras, task thresholds, randomisation).
- Paths are hard-coded: `/UniLace/UniLace/Build/<Scene>.x86_64`, `/UniLace/...`, `/catkin_ws/src/uni_lace/...`.

## Build / run (upstream)

`Makefile`: `install-from-source` (docker build of `Dockerfile`), `.compile` (clones ROS-TCP-Endpoint, catkin
build), `demo`, `start-live`, `start-gym`, `install-baseline` (clones robot_sl + yumi-moveit over SSH),
`run-baseline`. All targets assume a host X display and an `nvidia` runtime.

## Docker (replication)

- `Dockerfile` (upstream, untouched): CUDA 11.1 devel + ROS Noetic + MoveIt + Fast Downward. Builds as is.
- `docker/Dockerfile.demo`: on top of it adds Xvfb, Vulkan loader, X libs, xwd/ImageMagick/tesseract, the prebuilt
  players (`docker/fetch_build.sh`), wrappers that start each player with `-force-vulkan`, a 640x360 window,
  quality Low, 2 job workers and a log (`docker/unity_wrapper.sh`, `docker/install_unity_wrappers.sh`), and the catkin
  workspace (uni_lace + ROS-TCP-Endpoint + robot_sl + yumi-moveit, pinned commits).
- `docker/demo/run_demo.sh [baseline|gym|demo]` (default baseline) + `docker/demo/unilace_driver.py`: headless,
  self-terminating runs printing `[demo] RESULT: PASS|FAIL`. ROS master on `ROS_MASTER_PORT` (default 11699).
  - baseline: UniLaceLive + robot_sl (6-eyelet trial, ~12 min); must start within 30 s (scene no-motion watchdog).
  - gym: one step()/reset() with RGB-D observations (~1 min).
  - demo: README Demo scene; stochastic (often stalls / fails its own watchdog), retried up to 3 x 240 s.
- The scene scripts' Debug.Log output never reaches the player log headless; the baseline verdict comes from
  the `/groundtruth` JSON topic (`docker/demo/gt_monitor.py`: success, eyelet_to_be_laced), failures and Demo status by OCR
  (ImageMagick + tesseract) of the status panel drawn in the top-right of the Unity window
  (`screen_status()` in unilace_driver.py). `unity_metric_info` pauses the scene and redraws "Status: Success".
- robot_sl is patched at build time for MoveIt 1.1.16 (`compute_cartesian_path` lost `jump_threshold`).

```
docker build --progress=plain -t osrr/imperialcollegelondon__unilace:upstream .
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/imperialcollegelondon__unilace:demo .
docker run --rm --name osrr_unilace --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all --cpus=3 \
  osrr/imperialcollegelondon__unilace:demo                       # baseline trial
#   ... /UniLace/docker/demo/run_demo.sh gym | demo
```

GPU required (Unity renders with the NVIDIA Vulkan driver; there is no CPU-only path short of Mesa lavapipe/llvmpipe).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/imperialcollegelondon__unilace:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/imperialcollegelondon__unilace:demo osrr/imperialcollegelondon__unilace:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
