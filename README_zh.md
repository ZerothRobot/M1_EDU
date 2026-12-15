# M1 EDU

[English](README.md)

M1 EDU 是元点智能 M1 人形机器人学习、训练和部署强化学习策略的公开入口仓库。本仓库负责整理完整工作流，并链接持续维护的训练仓库和部署仓库。

## 主仓库（mjlab）

| 任务 | 仓库 |
| --- | --- |
| 在仿真环境中训练和评估行走策略 | [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) |
| 将行走策略部署到机器人 | [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab) |

<div align="center">
  <img src="assets/m1-edu-lab.png" alt="M1 EDU 开发工作台" width="760">
  <br>
</div>

<div align="center">
  <img src="assets/m1-edu-xray.png" alt="M1 EDU 内部结构参考图" width="420">
  <br>
</div>

## 工作流

1. 在 [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) 中训练行走策略，在仿真中回放并评估检查点。
2. 在 [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab) 中使用同一次训练的检查点和环境配置导出 ONNX 模型与策略配置。
3. 将模型、策略配置与 ARM64 策略库打包，按部署仓库说明安装宿主、上传策略并核对加载结果。

如需先部署示例策略，可直接从下文的“使用示例策略”开始。

## 训练

[训练指南](https://github.com/ZerothRobot/M1_EDU_Train_mjlab/blob/main/README.md)已在 Ubuntu 22.04 x86-64 环境下验证。需要 glibc 2.34 或更高版本、Git 和 uv。GPU 训练需要支持 CUDA 12.8 的 NVIDIA 驱动。

在 `M1_EDU_Train_mjlab/` 中安装依赖、检查配置并启动训练。

```bash
uv python install 3.12
uv sync --locked
nvidia-smi
uv run m1-edu-check --config-only
bash scripts/train.sh --env.scene.num-envs 2048
```

训练结果保存在 `logs/rsl_rl/m1_edu_velocity_json/<运行目录>/`。生成检查点后，运行 `uv run m1-edu-play --device cpu --viewer viser`，在浏览器中回放最新策略。归档时保留检查点、`params/env.yaml`、`params/agent.yaml` 和对应的关节 JSON 版本。

## 导出与部署

以下命令在 `M1_EDU_Deploy_mjlab/` 中执行。选择一种方式准备策略，再执行打包步骤。示例使用全新的 `dist/walk-v1/` 目录。

### 使用示例策略

解压并校验仓库附带的策略。此步骤无需 PyTorch 或训练文件。

```bash
mkdir -p dist/walk-v1/export
tar -xzf m1-edu-example-policy.tar.gz -C dist/walk-v1/export
(cd dist/walk-v1/export && sha256sum -c SHA256SUMS)
```

### 导出自训练策略

按[部署指南](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab/blob/main/README.md)安装导出依赖。将选定的 `model_<迭代号>.pt` 复制为 `training/checkpoint.pt`，将同一次训练的 `params/env.yaml` 复制到 `training/params/env.yaml`。导出目录必须尚未创建。

```bash
.venv/bin/python scripts/export_policy.py \
  --checkpoint training/checkpoint.pt \
  --training-config training/params/env.yaml \
  --output dist/walk-v1/export
```

### 打包与真机部署

以下命令使用预编译 ARM64 策略库，将 `policy.onnx`、`policy.json` 和运行所需文件打包。

```bash
python3 scripts/deploy.py package --build-dir prebuilt/arm64 \
  --policy-config dist/walk-v1/export/policy.json --output dist/walk-v1/arm64
```

训练仓库当前的执行器配置尚未经过真机验证。部署前核对固件兼容性和标定状态，支撑好机器人并使其失能。按部署指南安装宿主、上传策略并重启，在失能状态下核对模型、权重哈希和启动日志。

## 仓库职责

| 仓库 | 职责 |
| --- | --- |
| 本仓库 | 提供项目入口、工作流说明和跨仓库操作指引 |
| [M1_EDU_Train_mjlab](https://github.com/ZerothRobot/M1_EDU_Train_mjlab) | 维护 mjlab 任务配置、仿真资源、训练脚本、策略回放和训练日志 |
| [M1_EDU_Deploy_mjlab](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab) | 提供策略导出工具、CPU 推理库、C 接口、示例策略、宿主包及部署脚本 |

## 获取帮助

任务配置、训练和仿真回放问题请在[训练仓库](https://github.com/ZerothRobot/M1_EDU_Train_mjlab/issues)反馈。模型导出、打包、机器人连接和策略加载问题请在[部署仓库](https://github.com/ZerothRobot/M1_EDU_Deploy_mjlab/issues)反馈。项目文档和导航问题请在本仓库反馈。

## 旧版本（Isaac Gym）

- [M1_EDU_Train](https://github.com/ZerothRobot/M1_EDU_Train)
- [M1_EDU_Deploy](https://github.com/ZerothRobot/M1_EDU_Deploy)
