# Unity CLI（随包分发）

本目录是 `com.unity.pipeline` 包内自带的 Unity CLI，随包一起复制/安装即可使用，不依赖仓库中的其他文件；只要工程里有 `Packages/com.unity.pipeline`，即可离线运行 CLI。

## 内容

| 文件 | 说明 |
|------|------|
| `unity.exe` | Windows x64 便携版 Unity CLI，版本 `1.0.0-beta.13`（SHA-256：`9a63636402d8a087e9b67621f31b15fbe0f48eba130a91bdefb88b68aa717b20`） |
| `install.ps1` | Windows 安装脚本（下载到 `%LOCALAPPDATA%\Unity\bin` 并写入用户 PATH） |
| `install.sh` | macOS / Linux 安装脚本 |

## 免安装使用（便携版）

不执行安装脚本、不修改用户 PATH 时，直接运行：

```powershell
# 在工程根目录（包已放入 Packages/com.unity.pipeline）
.\Packages\com.unity.pipeline\cli\unity.exe --version
.\Packages\com.unity.pipeline\cli\unity.exe --help

# 或在仓库根目录
.\com.unity.pipeline\cli\unity.exe --version
```

若希望在当前 PowerShell 会话中像全局命令一样使用：

```powershell
$env:Path = "$PWD\Packages\com.unity.pipeline\cli;$env:Path"
unity --version
```

或者把该 `cli` 目录自行加入 PATH。

## 使用安装脚本

```powershell
# Windows（PowerShell）
& .\Packages\com.unity.pipeline\cli\install.ps1
# 指定版本：
& .\Packages\com.unity.pipeline\cli\install.ps1 -Target 1.0.0-beta.13
```

```bash
# macOS / Linux
bash ./Packages/com.unity.pipeline/cli/install.sh
# 指定版本：
UNITY_CLI_VERSION=1.0.0-beta.13 bash ./Packages/com.unity.pipeline/cli/install.sh
```

脚本默认从 `https://public-cdn.cloud.unity3d.com/hub/prod/cli/` 下载指定版本二进制并校验 SHA-256。

## 与 Pipeline 包的关系

- CLI 已随 `com.unity.pipeline` 包提供，Unity 2022 工程放入 `Packages/com.unity.pipeline` 后即可直接驱动编辑器；目录名必须严格为 `com.unity.pipeline`，不能带 `@` 后缀。
- 驱动 Unity 前请先阅读包内的 [UNITY-GUIDE.md](../UNITY-GUIDE.md)（即 `Packages/com.unity.pipeline/UNITY-GUIDE.md`）。
