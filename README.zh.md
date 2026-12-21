# X-Trainer 六个仿真场景

[中文](README.zh.md) | [English](README.md)

本仓库将 X-Trainer 的六个仿真场景打包为 8 个按编号排列的分卷。也可以在 [v1.0.0 发布页](https://github.com/Dobot-Edu/xtrainer-six-scenes/releases/tag/v1.0.0) 下载同一份压缩包。

克隆仓库后，运行以下命令合并分卷并校验 335 MiB 的压缩包。

```bash
git clone https://github.com/Dobot-Edu/xtrainer-six-scenes.git
cd xtrainer-six-scenes
cat xtrainer-six-scenes.tar.gz.part-* > xtrainer-six-scenes.tar.gz
echo '5ab95735539fc5d2e85268348b1b6b96a80fb609b67334654526a2dee9db0ede  xtrainer-six-scenes.tar.gz' | sha256sum -c -
```

压缩包包含 `assets/scenes/task1`、`task2`、`task3`、`gdcc_task1`、`gdcc_task2` 和 `gdcc_task3` 六个场景，以及这些场景依赖的厂商 USD 资源。模型权重和缓存未包含在内。

校验通过后，将压缩包放在 X-Trainer 项目的根目录下，并在该目录执行解压命令。

```bash
tar -xzf xtrainer-six-scenes.tar.gz
```

SHA-256: `5ab95735539fc5d2e85268348b1b6b96a80fb609b67334654526a2dee9db0ede`
