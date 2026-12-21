# X-Trainer six simulation scenes

[中文](README.zh.md) | [English](README.md)

![Scenes 6](https://img.shields.io/badge/Scenes-6-1666B0)
![Format USD](https://img.shields.io/badge/Format-USD-8552BA)
![Archive 8 parts](https://img.shields.io/badge/Archive-8%20parts-137B70?logo=files&logoColor=white)
![Size 335 MiB](https://img.shields.io/badge/Size-335%20MiB-415DA5)
![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0-468721?logo=github&logoColor=white)

The six X-Trainer simulation scenes are stored directly in this repository as eight numbered parts. The same archive is also available in the [v1.0.0 release](https://github.com/Dobot-Edu/xtrainer-six-scenes/releases/tag/v1.0.0).

Clone the repository and reassemble the 335 MiB archive:

```bash
git clone https://github.com/Dobot-Edu/xtrainer-six-scenes.git
cd xtrainer-six-scenes
cat xtrainer-six-scenes.tar.gz.part-* > xtrainer-six-scenes.tar.gz
echo '5ab95735539fc5d2e85268348b1b6b96a80fb609b67334654526a2dee9db0ede  xtrainer-six-scenes.tar.gz' | sha256sum -c -
```

The archive contains `assets/scenes/task1`, `task2`, `task3`, `gdcc_task1`, `gdcc_task2`, and `gdcc_task3`, along with the vendor USD assets used by the scenes. Model weights and caches are not included.

Extract the verified archive from the root of an X-Trainer project:

```bash
tar -xzf xtrainer-six-scenes.tar.gz
```

SHA-256: `5ab95735539fc5d2e85268348b1b6b96a80fb609b67334654526a2dee9db0ede`
