# Unity CLI 2022

> [认识 Unity CLI：在终端里操作 Unity](https://unity.com/cn/blog/meet-the-unity-cli)

让 **Unity 2022** 工程支持 Unity CLI 与 `com.unity.pipeline`（适配版 `1.2.0`）。只需把 `com.unity.pipeline` 一个目录放入工程的 `Packages/com.unity.pipeline`，即可**完全离线**完成安装（Pipeline 包、CLI 便携版与操作规范都在其中）。

已验证环境：Windows 11 + Unity 2022.3.62f3 + Unity CLI `1.0.0-beta.13`。

---

## 一、交给 AI 自动安装（推荐）

把下面这段话连同仓库地址发给 AI 编程工具（Codex / Claude Code / Cursor 等），让它自动安装：

```text
请把 https://github.com/WarrenMondeville/unity-cli-2022 安装到当前 Unity 2022 工程：
1. 将仓库中的 com.unity.pipeline 目录复制到本工程 Packages/com.unity.pipeline（目录名必须严格为 com.unity.pipeline，不能带 @ 后缀，不要修改包内 .meta）。
2. 将 Packages/com.unity.pipeline/UNITY-GUIDE.md 复制到工程根目录，并在 AGENTS.md 或 CLAUDE.md 中加入：进行 Unity 开发时，必须阅读并遵循 [UNITY-GUIDE.md](UNITY-GUIDE.md)。
3. 使用包内 CLI 验证：在工程根目录运行 .\Packages\com.unity.pipeline\cli\unity.exe status --until-ready，再运行 .\Packages\com.unity.pipeline\cli\unity.exe command editor status，确认 Pipeline Server 就绪；若未就绪，提示我打开 Unity 2022.3 并等待编译完成。
4. 安装完成后阅读并遵循 UNITY-GUIDE.md，之后统一通过 Unity CLI/Pipeline 操作 Unity，命令参考 Packages/com.unity.pipeline/Documentation~/。
```

---

## 二、手动安装

1. 将仓库内 `com.unity.pipeline` 目录整体复制到工程 `Packages/com.unity.pipeline`。
   - 目录名必须严格为 `com.unity.pipeline`，不能带 `@` 等后缀，否则 CLI 可能无法识别。
   - 复制方式无需修改 `manifest.json`，`packages-lock.json` 会以 `file:Packages/com.unity.pipeline` 记录。
   - 也可在 Unity **Window → Package Manager → + → Add package from git URL...** 添加：
     `https://github.com/WarrenMondeville/unity-cli-2022.git?path=/com.unity.pipeline`
2. 用 Unity 2022.3 打开工程并等待脚本编译完成，Pipeline Server 随编辑器自动启动。
3. 使用包内 CLI 验证（CLI 已随包提供，无需另外安装）：

```powershell
$env:Path = "$PWD\Packages\com.unity.pipeline\cli;$env:Path"
unity status --until-ready        # 等待并列出已连接的 Editor
unity command editor status       # 确认 Pipeline Server 可响应
```

CLI 的其他安装方式（安装脚本、官方在线安装）见 [cli/README.md](com.unity.pipeline/cli/README.md)。

---

## 三、使用

```powershell
unity status                        # 已连接的 Editor（端口、状态、工程、版本、PID）
unity pipeline list                 # Pipeline 包安装/可达状态
unity command                       # 列出当前 Editor 的命令组
unity command <group> <name> ...    # 执行命令，例如 unity command editor status
unity command editor set_auto_tick --enabled true   # 终端驱动时保持 Editor 响应，结束后设回 false
```

- 存在多个 Editor 实例时，用 `--project-path <工程路径>` 或环境变量 `UNITY_PROJECT_PATH` 指定目标。
- 连接开发版 Player：`unity command --runtime MyGame.exe runtime status`。
- 完整命令与排障见包内文档：`com.unity.pipeline/Documentation~/index.md`、`command-reference.md`、`connectivity.md`。
- （可选）安装技能：`npx skills add Unity-Technologies/skills --skill unity-pipeline`；包内 `.claude/skills/unity-pipeline/` 也有离线副本。

---

## 四、仓库内容

| 路径 | 说明 |
|------|------|
| `com.unity.pipeline/` | 唯一需要放入工程的目录：适配 Unity 2022 的 Pipeline 包 `1.2.0` |
| `com.unity.pipeline/cli/` | 便携版 `unity.exe`（`1.0.0-beta.13`）与安装脚本，见 [cli/README.md](com.unity.pipeline/cli/README.md) |
| `com.unity.pipeline/UNITY-GUIDE.md` | Agent 操作规范 |
| `com.unity.pipeline/Documentation~/` | 包内完整文档 |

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
