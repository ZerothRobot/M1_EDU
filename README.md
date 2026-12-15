# M1 EDU

[中文说明](README_zh.md)

M1 EDU is the public entry point for learning, training, and deploying reinforcement-learning policies on the Zeroth M1 humanoid robot. This repository organizes the workflow and points to the maintained training and deployment repositories.

## Main repositories (mjlab)

| Task | Repository |
| --- | --- |
| Train and evaluate walking policies in simulation | [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) |
| Deploy a walking policy on the robot | [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab) |

<div align="center">
  <img src="assets/m1-edu-lab.png" alt="M1 EDU development workspace" width="760">
  <br>
</div>

<div align="center">
  <img src="assets/m1-edu-xray.png" alt="M1 EDU internal structure reference" width="420">
  <br>
</div>

## Workflow

1. Train a walking policy in [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) and evaluate the checkpoint in simulation.
2. In [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab), export the ONNX model and policy configuration using the checkpoint and environment configuration from the same run.
3. Package the policy with the ARM64 library, install the host on the robot, upload the package, and verify which policy loaded.

To try the bundled policy first, go directly to [Use the example policy](#use-the-example-policy).

## Training

The [training guide](https://github.com/ZerothRobot/M1_EDU_Train_mjlab/blob/main/README.en.md) covers setup on Ubuntu 22.04 x86-64. You need glibc 2.34 or later, Git, and uv. GPU training requires an NVIDIA driver that supports CUDA 12.8.

Run these commands in `M1_EDU_Train_mjlab/` to install dependencies, check the configuration, and start training.

```bash
uv python install 3.12
uv sync --locked
nvidia-smi
uv run m1-edu-check --config-only
bash scripts/train.sh --env.scene.num-envs 2048
```

Training runs are saved under `logs/rsl_rl/m1_edu_velocity_json/<run>/`. Once a checkpoint is available, run `uv run m1-edu-play --device cpu --viewer viser` to replay the latest policy in a browser. Archive the checkpoint with `params/env.yaml`, `params/agent.yaml`, and the matching joint JSON version.

## Export and deployment

Run the following commands in `M1_EDU_Deploy_mjlab/`. Choose one of the two options below, then package the policy. The examples assume a fresh `dist/walk-v1/` directory.

### Use the example policy

Extract and verify the bundled policy. This option requires no PyTorch installation or training files.

```bash
mkdir -p dist/walk-v1/export
tar -xzf m1-edu-example-policy.tar.gz -C dist/walk-v1/export
(cd dist/walk-v1/export && sha256sum -c SHA256SUMS)
```

### Export your own policy

Install the export dependencies from the [deployment guide](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab/blob/main/README_EN.md). Copy the selected `model_<iteration>.pt` to `training/checkpoint.pt` and the same run’s `params/env.yaml` to `training/params/env.yaml`. The export directory must not already exist.

```bash
.venv/bin/python scripts/export_policy.py \
  --checkpoint training/checkpoint.pt \
  --training-config training/params/env.yaml \
  --output dist/walk-v1/export
```

### Package and deploy

Use the prebuilt ARM64 library to package `policy.onnx`, `policy.json`, and the runtime files.

```bash
python3 scripts/deploy.py package --build-dir prebuilt/arm64 \
  --policy-config dist/walk-v1/export/policy.json --output dist/walk-v1/arm64
```

The training repository’s current actuator configuration has not been verified on hardware. Before deployment, check firmware compatibility and calibration, support the robot, and disable its actuators. Follow the deployment guide to install the host, upload the policy, and reboot. Keep the actuators disabled while checking the model, weight hash, and startup log.

## Repository roles

| Repository | Responsibilities |
| --- | --- |
| This repository | Project navigation, workflow documentation, and instructions that span both repositories |
| [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) | mjlab task configuration, simulation assets, training scripts, policy playback, and training logs |
| [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab) | Policy export, CPU inference library, C API, example policy, host package, and deployment scripts |

## Getting help

Report task configuration, training, and simulation playback issues in the [training repository](https://github.com/ZerothRobot/M1_EDU_Train_mjlab/issues). Report export, packaging, connectivity, and policy loading issues in the [deployment repository](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab/issues). Use this repository for project documentation and navigation issues.

## Legacy repositories (Isaac Gym)

- [M1_EDU_Train](https://github.com/ZerothRobot/M1_EDU_Train)
- [M1_EDU_Deploy](https://github.com/ZerothRobot/M1_EDU_Deploy)
