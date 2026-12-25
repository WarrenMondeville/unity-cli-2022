# Unity CLI 独立子项目

本目录是 `unity-cli-2022` 仓库中单独提取出的 CLI 子项目，包含便携版二进制与官方安装脚本，不依赖父目录的其他文件。

## 内容

| 文件 | 说明 |
|------|------|
| `unity.exe` | Windows x64 便携版 Unity CLI，版本 `1.0.0-beta.13`（SHA-256：`9a63636402d8a087e9b67621f31b15fbe0f48eba130a91bdefb88b68aa717b20`） |
| `install.ps1` | Windows 官方安装脚本（下载到 `%LOCALAPPDATA%\Unity\bin` 并写入用户 PATH） |
| `install.sh` | macOS / Linux 官方安装脚本 |

## 免安装使用（便携版）

不执行安装脚本、不修改用户 PATH 时，直接运行：

```powershell
# Windows (PowerShell)
.\cli\unity.exe --version
.\cli\unity.exe --help
```

若希望在当前会话中像全局命令一样使用：

```powershell
$env:Path = "$PWD\cli;$env:Path"
unity --version
```

或者把 `cli` 目录自行加入 PATH。

## 使用官方安装脚本

```powershell
# Windows (PowerShell)
& .\cli\install.ps1
# 指定版本：
& .\cli\install.ps1 -Target 1.0.0-beta.13
```

```bash
# macOS / Linux
bash ./cli/install.sh
# 指定版本：
UNITY_CLI_VERSION=1.0.0-beta.13 bash ./cli/install.sh
```

脚本默认从 `https://public-cdn.cloud.unity3d.com/hub/prod/cli/` 下载指定版本二进制并校验 SHA-256。

## 与 Pipeline 包的关系

- CLI 只负责发送命令与驱动编辑器，Unity 2022 工程需同时放入仓库根目录的 `com.unity.pipeline`（目录名必须严格为 `com.unity.pipeline`，不能带 `@` 后缀）。
- 驱动 Unity 前请先阅读仓库根目录的 [UNITY-GUIDE.md](../UNITY-GUIDE.md)。
