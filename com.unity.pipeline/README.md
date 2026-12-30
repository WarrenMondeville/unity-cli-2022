# Unity Pipeline Package（Unity 2022 适配版）

[![Unity Version](https://img.shields.io/badge/Unity-2022.3-blue.svg)](https://unity.com/releases/editor/whats-new/2022.3)

本目录是 `com.unity.pipeline`（`1.2.0`）针对 **Unity 2022** 的适配版本，随仓库 [unity-cli-2022](https://github.com/WarrenMondeville/unity-cli-2022) 分发。它把运行中的 Unity Editor（或开发版 Player）通过本地 HTTP API 暴露给外部工具、脚本与 Agent，使其可以远程执行命令。

把本目录整体放入 Unity 2022 工程的 `Packages/com.unity.pipeline`，即可**离线**获得：

- Pipeline 包本体（随编辑器启动内置 Pipeline Server，端口 `7800-7849`；开发版 Player 端口 `7900-7949`）
- Unity CLI 便携版与安装脚本（`cli/`）
- Agent 操作规范（`UNITY-GUIDE.md`）与技能说明（`.claude/skills/unity-pipeline/`）

已验证环境：Windows 11 + Unity 2022.3.62f3 + Unity CLI `1.0.0-beta.13`。

## 安装

官方 `com.unity.pipeline` 面向 Unity 6.0+，Unity 2022 工程无法通过 `unity pipeline install` 或 Package Manager 在线安装。请任选以下方式：

### 方式一：复制到工程（离线可用）

1. 将本目录整体复制到工程 `Packages/com.unity.pipeline`。
   - 目录名必须严格为 `com.unity.pipeline`，不能带 `@` 等后缀（如 `com.unity.pipeline@a1b2c3d4`）；否则即使 Pipeline Server 能启动，CLI 仍可能无法识别。
2. 作为 embedded 包无需修改 `manifest.json`，`packages-lock.json` 会以 `file:Packages/com.unity.pipeline` 记录。
3. 用 Unity 2022.3 打开工程并等待脚本编译完成。

### 方式二：Package Manager 从 Git URL 添加

1. 在 Unity 2022.3 中打开工程，打开 **Window → Package Manager**。
2. 点击左上角 `+` → **Add package from git URL...**，粘贴并点击 Add：

   ```
   https://github.com/WarrenMondeville/unity-cli-2022.git?path=/com.unity.pipeline
   ```

   也可在 `Packages/manifest.json` 的 `dependencies` 中直接加入同一 URL（等效）：

   ```json
   "com.unity.pipeline": "https://github.com/WarrenMondeville/unity-cli-2022.git?path=/com.unity.pipeline"
   ```

3. 需要本机已安装 Git 并在 PATH 中，且网络可访问 GitHub（私有/受限网络需配置凭据或代理）。

> 官方流程（仅适用于 Unity 6.0+）：`unity pipeline install` 默认作用于当前目录，或 `unity pipeline install --project-path <工程路径>`。

## 使用包内 CLI

CLI 已随包提供，无需额外下载。工程内路径为 `Packages\com.unity.pipeline\cli\unity.exe`（Windows x64 便携版，版本 `1.0.0-beta.13`）：

```powershell
# 在工程根目录直接运行
.\Packages\com.unity.pipeline\cli\unity.exe --version

# 或在当前 PowerShell 会话中加入 PATH 后使用 unity 命令
$env:Path = "$PWD\Packages\com.unity.pipeline\cli;$env:Path"
unity --version
```

其他方式见 [cli/README.md](cli/README.md)：

- 使用包内安装脚本：`cli/install.ps1`（Windows）/ `cli/install.sh`（macOS / Linux），从 Unity CDN 下载指定版本并校验 SHA-256。
- 官方在线安装：`irm https://unity.com/install.ps1 | iex`（Windows）或 `curl -fsSL https://unity.com/install.sh | bash`（macOS / Linux）；网络被重定向时请指定版本 `1.0.0-beta.13`。

## 验证连接

用 Unity 2022.3 打开工程并等待编译完成后，Pipeline Server 随编辑器自动启动：

```powershell
unity status --until-ready        # 等待并列出已连接的 Editor：端口、状态、工程、版本、PID
unity pipeline list               # 查看 hasPipelinePackage / pipelineServer.isReachable
unity command editor status       # 确认 Pipeline Server 可响应
```

> 工程已在编辑器中打开时，包会在下一次刷新（通常切回 Unity 窗口获取焦点时）生效。`unity status` 若显示 `STATUS_PIPELINE_LOAD_PENDING`，请切到 Unity 编辑器窗口触发刷新；若 `safeMode` 为真，说明编辑器因编译错误进入安全模式，Pipeline Server 不会响应，需要先修复错误或退出安全模式。

## 连接运行中的 Editor

存在多个 Editor 实例时，务必显式指定工程路径（参数或环境变量 `UNITY_PROJECT_PATH`），或直接在工程目录下执行命令：

```powershell
# 设置环境变量后后续命令自动生效
$env:UNITY_PROJECT_PATH = "E:\YourProject"

# 列出当前 Editor 的命令组
unity command

# 指定工程连接
unity command --project-path E:\YourProject

# 执行某条命令
unity command editor status --project-path E:\YourProject
```

命令按组组织：`unity command <group> <name>` 执行命令，`unity command <group>` 列出组内命令，`unity command --query <关键词>` 按关键词搜索，`unity command --tags` 列出可用标签。命令组列表见 [Command reference](Documentation~/command-reference.md)，连接问题见 [Connectivity](Documentation~/connectivity.md)。

终端驱动的 Editor 处于非焦点状态会被 Unity 降频，执行操作前建议开启自动 tick，结束后还原：

```powershell
unity command editor set_auto_tick --enabled true
# ... 执行操作 ...
unity command editor set_auto_tick --enabled false
```

## 连接运行中的开发版 Player（Runtime）

要连接运行中的开发版 Player 而不是 Editor，可使用 `--runtime`（按进程名）或 `--runtime-path`（按 runtime 端口文件位置）。这两个选项需写在 `command` 之后、命令组之前：

```powershell
# 按 Player 进程/可执行文件名
unity command --runtime MyGame.exe runtime status

# 按 runtime 端口文件所在路径
unity command --runtime-path "C:\Builds\MyGame" runtime status
```

`--runtime-path` 指向 `.unity-pipeline-runtime-port` 文件所在位置：

- **Windows**：端口文件位于 Player 可执行文件旁，传入该目录即可：

  ```powershell
  unity command --runtime-path "C:\Builds\MyGame" runtime status
  ```

- **macOS**：传入 `.app` 包路径：

  ```bash
  unity command --runtime-path "/Users/me/Builds/MyGame.app" runtime status
  ```

更多连接问题见 [Connectivity](Documentation~/connectivity.md)。

## 文档与规范

- 完整命令参考、连接排查、Runtime 与 Method Reload 指南见 [Pipeline documentation](Documentation~/index.md)
- Agent 操作规范见 [UNITY-GUIDE.md](UNITY-GUIDE.md)，技能说明见 `.claude/skills/unity-pipeline/SKILL.md`
- 仓库级安装与使用说明见 [unity-cli-2022 README](https://github.com/WarrenMondeville/unity-cli-2022#readme)

## License

com.unity.pipeline is made available under the [Unity Terms of Service](https://unity.com/legal/terms-of-service). See [LICENSE.md](LICENSE.md) for more legal information.

本目录中新增的适配与说明文件（`cli/`、`UNITY-GUIDE.md` 等）仅用于 Unity 2022 兼容性适配与本地验证，不代表 Unity Technologies。

## 贡献

本仓库是 Unity 2022 适配分发，不替代官方包。适配相关问题请提交至[本仓库 Issues](https://github.com/WarrenMondeville/unity-cli-2022/issues)；包本体问题请提交至 [Unity-Technologies/com.unity.pipeline](https://github.com/Unity-Technologies/com.unity.pipeline/issues)。
