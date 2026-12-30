# Unity CLI 2022

> [认识 Unity CLI：在终端里操作 Unity](https://unity.com/cn/blog/meet-the-unity-cli)

本仓库用于在 **Unity 2022** 工程中启用 Unity CLI 与 `com.unity.pipeline`。只需把 `com.unity.pipeline` 一个目录放入工程的 `Packages/com.unity.pipeline`，即可**完全离线**完成安装（Pipeline 包、CLI 便携版与操作规范都在其中）：

| 路径 | 说明 |
|------|------|
| `com.unity.pipeline/` | 唯一需要放入工程的目录：已适配 Unity 2022 的 Pipeline 包（`1.2.0`） |
| `com.unity.pipeline/cli/` | 包内自带的 Unity CLI：Windows x64 便携版 `unity.exe`（`1.0.0-beta.13`）与安装脚本，详见 [cli/README.md](com.unity.pipeline/cli/README.md) |
| `com.unity.pipeline/UNITY-GUIDE.md` | 包内自带的 Agent 操作规范 |

已验证环境：Windows 11 + Unity 2022.3.62f3 + Unity CLI `1.0.0-beta.13`。

---

## 一、安装 Unity CLI

> 把 `com.unity.pipeline` 放入工程后，CLI 已随包提供，可直接使用 `Packages\com.unity.pipeline\cli\unity.exe`，无需额外安装。以下命令路径以仓库根目录为例。

### 方式 A：使用包内便携版（Windows，免安装、离线可用）

`com.unity.pipeline/cli/unity.exe` 是 Windows x64 便携版，无需运行安装器、不修改用户 PATH：

```powershell
.\com.unity.pipeline\cli\unity.exe --version
# 1.0.0-beta.13
```

当前 PowerShell 会话中直接使用 `unity` 命令：

```powershell
$env:Path = "$PWD\com.unity.pipeline\cli;$env:Path"
unity --version
```

长期使用可自行将 `com.unity.pipeline\cli` 目录加入 PATH。

### 方式 B：使用包内安装脚本（Windows / macOS / Linux）

```powershell
# Windows（PowerShell）
powershell -ExecutionPolicy Bypass -File .\com.unity.pipeline\cli\install.ps1 -Target 1.0.0-beta.13
```

```bash
# macOS / Linux
UNITY_CLI_VERSION=1.0.0-beta.13 bash ./com.unity.pipeline/cli/install.sh
```

- 安装脚本会从 Unity CDN 下载指定版本并校验 SHA-256。
- Windows 默认安装到 `%LOCALAPPDATA%\Unity\bin\unity.exe` 并写入用户 PATH；设置 `UNITY_CLI_HOME` 可改为 `<UNITY_CLI_HOME>\bin`（同样写入用户 PATH）。
- macOS / Linux 默认使用 Linux 的 `~/.local/bin` 或 macOS 的 `~/.unity` 布局。
- 安装后需新开终端（或重新加载环境变量）再运行 `unity --version`。

### 方式 C：官方在线安装

```powershell
# Windows (PowerShell)
irm https://unity.com/install.ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://unity.com/install.sh | bash
```

如果安装后仍是旧版 `0.1.x`（官方下载地址可能被网络重定向），请改用指定版本 `1.0.0-beta.13`：

```powershell
# Windows (PowerShell)
& ([scriptblock]::Create((irm https://unity.com/install.ps1))) -Target 1.0.0-beta.13
```

```bash
# macOS / Linux
curl -fsSL https://unity.com/install.sh | UNITY_CLI_VERSION=1.0.0-beta.13 bash
```

### 确认安装

```powershell
unity --version
```

`unity --help` 可查看全部子命令；`unity self-update` 可更新 CLI。

---

## 二、在 Unity 2022 工程中安装 Pipeline 包

`com.unity.pipeline` 官方包面向 Unity 6.0+，Unity 2022 工程无法通过 `unity pipeline install` 或 Package Manager 在线安装。请使用本仓库已适配的包（包内已包含 CLI 便携版 `cli/unity.exe` 与 `UNITY-GUIDE.md`，安装后即可离线使用），任选以下一种方式安装。

### 方式 A：Package Manager 从 Git URL 添加

1. 在 Unity 2022.3 中打开工程，打开 **Window → Package Manager**。
2. 点击左上角 `+` → **Add package from git URL...**，粘贴并点击 Add：

   ```
   https://github.com/WarrenMondeville/unity-cli-2022.git?path=/com.unity.pipeline
   ```

   > 本仓库的包位于 `com.unity.pipeline` 子目录，必须带 `?path=/com.unity.pipeline`；可在末尾追加 `#main` 或提交哈希固定版本。安装后 CLI 与规范位于 `Library/PackageCache/com.unity.pipeline@<hash>/cli/unity.exe` 与 `.../UNITY-GUIDE.md`。
3. 也可在 `Packages/manifest.json` 的 `dependencies` 中直接加入同一 URL（等效），保存后等待 Unity 解析完成：

   ```json
   "com.unity.pipeline": "https://github.com/WarrenMondeville/unity-cli-2022.git?path=/com.unity.pipeline"
   ```
4. 需要本机已安装 Git 并在 PATH 中，且网络可访问 GitHub（私有/受限网络需配置凭据或代理）。
5. 解析完成后继续执行下方「打开工程并验证连接」。

### 方式 B：复制到工程 Packages 目录（离线可用）

1. 将仓库内整个 `com.unity.pipeline` 目录复制到工程 `Packages/com.unity.pipeline`。
   - 目录名必须严格为 `com.unity.pipeline`，不能带 `@` 等后缀（如 `com.unity.pipeline@a1b2c3d4`）；否则即使 Pipeline Server 能启动，CLI 仍可能无法识别。
   - 作为 embedded 包放入 `Packages/` 后无需修改 `manifest.json`，`packages-lock.json` 会以 `file:Packages/com.unity.pipeline` 记录。
   - 复制后工程内即包含 CLI（`Packages\com.unity.pipeline\cli\unity.exe`）与 `Packages\com.unity.pipeline\UNITY-GUIDE.md`，无需其他文件即可离线使用。

### 打开工程并验证连接

1. 用 Unity 2022.3 打开工程并等待脚本编译完成，Pipeline Server 随编辑器自动启动（Editor 端口 `7800-7849`，开发版 Player 端口 `7900-7949`）。
2. 验证连接（下例假设 `unity` 已在 PATH 中；否则改用 `Packages\com.unity.pipeline\cli\unity.exe` 或仓库内 `.\\com.unity.pipeline\\cli\\unity.exe`）：

```powershell
unity status --until-ready        # 等待并列出 Editor：端口、状态、工程、版本、PID
unity pipeline list               # 列出 Editor 及 hasPipelinePackage / pipelineServer.isReachable
unity command editor status       # 确认 Pipeline Server 可响应
```

> 提示：工程已在编辑器中打开时，包会在下一次刷新（通常切回 Unity 窗口获取焦点时）生效。`unity status` 若显示 `STATUS_PIPELINE_LOAD_PENDING`，请切到 Unity 编辑器窗口触发刷新；若 `safeMode` 为真，说明编辑器因编译错误进入安全模式，Pipeline Server 不会响应，需要先修复错误或退出安全模式。

（备选）如需自行适配官方最新版包：从 Unity Registry 获取 `com.unity.pipeline` 源码放入工程 `Packages/com.unity.pipeline`，修复 API 兼容编译错误，并将 `Microsoft.CodeAnalysis*`、`System.Collections.Immutable`、`System.Reflection.Metadata` 等 DLL 的 `.meta` 转为兼容的 v2 格式。本仓库 `com.unity.pipeline` 已完成上述适配。

> 官方流程（仅适用于 Unity 6.0+）：`unity pipeline install` 默认作用于当前目录，或 `unity pipeline install --project-path <工程路径>`。

---

## 三、使用 Unity CLI 驱动 Unity 2022

> 以下命令中的 `unity` 若未加入 PATH，请替换为包内路径：工程中为 `Packages\com.unity.pipeline\cli\unity.exe`，仓库中为 `.\com.unity.pipeline\cli\unity.exe`。

### 指定目标 Editor

存在多个 Editor 实例时，务必显式指定工程路径（参数或环境变量），或直接在工程目录下执行命令：

```powershell
# 方式 1：命令行参数
unity command editor status --project-path E:\YourProject

# 方式 2：当前会话设置环境变量，后续命令自动生效
$env:UNITY_PROJECT_PATH = "E:\YourProject"
unity status --until-ready
unity command editor status

# 方式 3：进入工程目录执行
cd E:\YourProject
unity status
```

### 常用命令

```powershell
unity status                          # 列出已连接的 Editor（端口、状态、工程、版本、PID）
unity pipeline list                   # 列出 Editor 及 Pipeline 包安装/可达状态
unity command                         # 列出当前 Editor 的命令组
unity command <group>                 # 列出某命令组的命令
unity command <group> <name> [args]   # 执行命令，例如：
unity command editor status
unity command --query <关键词>        # 按关键词搜索命令
unity command --tags                  # 列出可用标签
```

> 命令参考：完整命令组与参数见 `com.unity.pipeline/Documentation~/command-reference.md`，单条命令参数可用 `unity command <group> <name> --help` 查看。`unity command --help` 还提供 `--json`、`--detail`、`--timeout`、`--detach`（长任务转后台）等选项。

### 保持 Editor 响应

终端驱动的 Editor 处于非焦点状态会被 Unity 降频，执行操作前建议开启自动 tick，结束后还原：

```powershell
unity command editor set_auto_tick --enabled true
# ... 执行操作 ...
unity command editor set_auto_tick --enabled false
```

自动 tick 在 Editor 退出后失效，重启后需重新设置；默认关闭。

### 连接运行中的开发版 Player

```powershell
# 按 Player 进程/可执行文件名
unity command --runtime MyGame.exe runtime status

# 按 runtime 端口文件所在路径（Windows 为 Player 可执行文件所在目录）
unity command --runtime-path "C:\Builds\MyGame" runtime status
```

`--runtime` / `--runtime-path` 需写在 `command` 之后、命令组之前；`console write`、`runtime set_time_scale`、`runtime status` 仅在 Runtime 服务器可用。

### 退出码速查

| 退出码 | 含义 | 处理建议 |
|:---:|------|------|
| `2` | 参数错误，未执行 | 按报错修正命令行，不要原样重试 |
| `6` | 命令已执行但失败 | 阅读错误信息，重试同一调用无效 |
| `8` | 测试执行且有失败 | 先修复失败用例再重跑 |
| `12` | 无 Editor 响应 | 编译/域重载期间常见，稍后重试；持续出现说明 Editor 未开或被阻塞 |
| `13` | 未知命令或未找到内容 | 从报错列出的候选中按语义选择，或用 `unity command --query` 搜索 |
| `14` | 超时 | "未启动"表示被其他命令占用可稍后重试；"未完成"需先确认结果再决定是否重试 |

---

## 四、安装技能与操作规范

安装 `com.unity.pipeline` 后，让 AI：

1. 安装技能：`npx skills add Unity-Technologies/skills --skill unity-pipeline`（包内 `com.unity.pipeline/.claude/skills/unity-pipeline` 也包含一份技能说明，可按需复制到工程的 `.claude/skills/`，无需联网）
2. 操作规范 [UNITY-GUIDE.md](com.unity.pipeline/UNITY-GUIDE.md) 已随包提供（`Packages/com.unity.pipeline/UNITY-GUIDE.md`）；将其复制到工程根目录，或在 `AGENTS.md` / `CLAUDE.md` 中直接引用包内路径。
3. 在 `AGENTS.md` 或 `CLAUDE.md` 中加入：

   ```markdown
   进行 Unity 开发时，必须阅读并遵循 [UNITY-GUIDE.md](UNITY-GUIDE.md)。
   ```

---

## ⚖️ 免责声明

> 本仓库以 MIT 许可发布，但该许可仅适用于本仓库作者所做的修改及原创内容。Unity CLI、安装脚本及其下载的二进制文件仍受 Unity 适用的许可条款、服务条款及第三方许可证约束。
>
> 本仓库提供 Unity 2022 环境下的兼容性与技术方案评估参考。仓库内的 Unity CLI 二进制与 `com.unity.pipeline` 包均来源于 Unity，收录仅用于兼容性验证，其权利归 Unity Technologies 所有。
>
> 本仓库无意替代 Unity Technologies 提供的任何官方软件或软件包。原始软件、脚本及其中的源代码、二进制文件和其他受保护材料，仍受其适用的许可条款、服务条款及第三方许可证约束。
>
> 本项目与 Unity Technologies 无关联，亦未获其赞助、认可或授权。“Unity”及相关名称、标识和商标均归 Unity Technologies 或其关联方所有；本仓库中对其的提及仅用于识别兼容目标，不构成任何商标使用许可。
>
> 本仓库按“现状”提供，不提供任何明示或默示保证，包括但不限于适销性、特定用途适用性、非侵权性、稳定性、安全性或与任何 Unity 版本的兼容性保证。使用者应自行测试，并自行承担使用本项目所产生的一切风险与责任。
