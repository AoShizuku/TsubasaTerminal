# 跨平台实施清单

目标：开发者在 Linux 或 Windows 上，从干净检出到热更新、调试、完整回归和本平台出包，都能独立完成。用户在两端可用同一套 SSH、文件、Agent 和 CLI 功能。macOS 尽力支持，当前没有实机验收条件。

| 平台 | 首批目标 | 验收要求 |
| --- | --- | --- |
| Linux x64 | Arch KDE Wayland 日常开发；Ubuntu GNOME 验证；兼顾 X11 / XWayland；AppImage、deb | 必验，含真实桌面和安装产物 |
| Windows x64 | Windows 10 / 11，保留 NSIS、命名管道和 PowerShell 集成 | 必验，含真实桌面和安装产物 |
| macOS arm64 / x64 | 尝试在 macOS runner 构建 DMG、运行自动化 | 按架构记录结果；实机未验项保留，不阻塞 Linux / Windows |

范围是 SSH 客户端及其开发工具链。本机 Shell / PTY、Linux arm64 和其他分发格式另行规划。

**跟踪方式**：完成一项并验证后勾选；涉及两端的公共项须两端通过。验证记录附在对应提交或 PR，写明提交号、平台、桌面后端、命令和结果。失败或缺设备的项保持未勾选，注明原因。各阶段随实现补测试和相关专题文档，最后一阶段只做汇总验收。

## 1. 建立可复现的开发环境

- [ ] 从干净检出在 Linux 和 Windows 验证 Node.js 22、npm 版本和 `npm ci`。核对锁文件的注册表来源、依赖安装脚本策略、Electron 二进制与可选原生模块，记录可复现的安装步骤。
- [ ] 在 [开发手册](development.md) 列出 Arch / Ubuntu 的 Electron 运行库、字体、密钥环和图形测试依赖，提供原生 Wayland 与 X11 调试方式。
- [ ] 在两端执行 `npm run build:cli`、`npm run dev` 和 `npm run build`；验证热更新、DevTools、重启与退出。隔离开发、测试与正式版的配置、CLI 地址和安装目录，避免互相覆盖。
- [ ] 跑 `npm test`、`npm run typecheck` 和含构建的全量 e2e 建立基线。按公共缺陷、平台专属行为、环境缺失分类，保留失败用例和复现命令。

## 2. 统一系统凭据存储

- [ ] 收拢 `src/main/hosts.ts` 与 `src/main/llm/profiles.ts` 的机密读写；仅主进程接触解密结果。核对 Windows DPAPI、Linux KWallet / Secret Service 和 macOS Keychain 的后端状态。
- [ ] 覆盖密钥环缺失、锁定、Linux `basic_text`、解密和写盘失败。禁止静默以 `plain:` 保存新机密；明确反馈失败并回滚，保留原密文与其他配置。
- [ ] 兼容旧 `plain:` 数据和测试预置，验证安全迁移失败可恢复。用真实系统存储完成 SSH 凭据、sudo 密码和模型密钥保存、重启、读取与清除测试。

## 3. 打通跨平台 CLI

入口：[CLI 设计](cli-bridge-design.md)、`src/shared/cli.ts`、`src/main/cli/`、`src/cli/index.ts`。

- [ ] 服务端与客户端共用地址解析。Windows 保留命名管道；Linux 优先使用 `$XDG_RUNTIME_DIR`，缺失时及 macOS 使用用户私有目录下的绝对路径 Unix Socket。保留测试覆盖入口。
- [ ] 验证目录和 Socket 的归属、权限、路径长度、重复启动、异常退出残留和重启清理。不得移除活跃实例的端点；启动失败要反馈，并保持开关状态与实际监听一致。
- [ ] 增加从不同工作目录启动 GUI 和 CLI 的 e2e，覆盖连接成功、服务未开、握手失败和重新启用。保持默认关闭、同用户信任边界、既有审批、闸门与审计。
- [ ] 拆分安装逻辑：Windows 保留三种 shim 和用户 PATH；Linux / macOS 安装可执行的 POSIX shim，优先 `~/.local/bin`，检测 PATH 并提供配置指引，不自动改写 shell 配置。
- [ ] 验证 CLI 资源与用户数据定位、含空格和引号的路径、可执行权限、升级自愈及卸载。AppImage 重启后不得依赖上次临时挂载路径；核对 macOS `.app` 内资源布局。
- [ ] 明确没有 `WT_SESSION` 时的会话绑定规则；验证多终端隔离和显式 `TSUBASA_CLIENT`。更新帮助、设置页与 Skill 示例，保留用户手改内容。
- [ ] 用真实 shell 经 shim 调用 CLI，断言成功和失败的 stdout、stderr、退出码。开发版先验，阶段 6 使用实际安装产物复验。

## 4. 桌面交互与文件操作

- [ ] 按 [焦点设计](focus-design.md) 统一快捷键、菜单与提示。核对复制、粘贴、审批、标签切换和终端 `Ctrl+C`；人工输入继续走 `sendHumanInput`，粘贴不得重复发送。
- [ ] 在 KDE Wayland、GNOME 和 X11 下验证窗口大小、最大化、恢复、失焦回焦与多屏缩放。Wayland 不支持绝对定位时交由合成器摆放，仍验证窗口可见、尺寸和可操作性。
- [ ] 真人检查最小窗口、标题栏、中文输入法、等宽字体回退、全角字符、剪贴板、右键与通知；回归 Windows 原生窗口控件和快捷键。
- [ ] 覆盖本地 SSH 配置导入、密钥选择、文件选择器、SFTP 和终端传输。验证中文、空格、大小写与无写权限目录；本地路径按宿主处理，远端路径始终按 POSIX 处理。

## 5. 让两端运行同一套回归

- [ ] 将 `e2e/cli.spec.ts` 的固定管道名换成隔离的测试端点；`e2e/appearance.spec.ts` 使用可用字体。移除公共用例对 PowerShell、Consolas 和固定窗口坐标的依赖。
- [ ] 公共用例覆盖 SSH、提权、文件、Agent、审批、焦点与 CLI。只对系统专属断言做平台筛选，列明替代覆盖；Windows 保留 PowerShell 5.1 / 7 和原生命中测试，Linux 增加 POSIX shim 与 Wayland 专项。
- [ ] 在两端直接运行 `npm run test:e2e:daily` 和 `npm run test:e2e`。Linux 可用 Xvfb 配合窗口管理器稳定跑自动化，另在原生 Wayland 跑交互专项，分别记录结果。
- [ ] 让 [.github/workflows/ci.yml](../.github/workflows/ci.yml) 在 Ubuntu 与 Windows 运行静态检查和三层快速测试。按开发手册保留本地 Electron 验收，补充 Linux 真机 smoke 的配置与执行说明。

## 6. 原生出包与发布流程

- [ ] 扩展 [构建配置](../electron-builder.yml) 和 npm 脚本，保留 `build:win`，增加 `build:linux`、`build:mac`。按架构区分产物名，核对图标、桌面入口、deb 元数据、原生模块 ABI 与 `npmRebuild` 策略。
- [ ] 检查应用文件白名单、许可文件、asar 外 CLI 和 `runAsNode` fuse；保留 `publish: null` 与 `--publish never`，防止构建阶段自行发布。
- [ ] 在 Linux 实际运行 AppImage、安装 deb，在 Windows 安装 NSIS。逐包验证启动、升级、退出重开、凭据读写、SSH 连接、CLI 和卸载；移动 AppImage 后重开并从另一个目录调用 CLI。
- [ ] 改造 [发布工作流](../.github/workflows/release.yml)：保留 tag、版本、main 与 CHANGELOG 校验；原生 runner 分别构建，统一汇总附件与校验和。Windows 或 Linux 必需产物缺失时停止发布；macOS 失败须显式报告并排除失败产物。
- [ ] 用不发布的构建演练核对附件清单和失败分支；实际打 tag 与发布按[开发手册](development.md)另行授权。

## 7. macOS 尽力支持（可并行）

- [ ] 适配应用菜单、Command 快捷键和交通灯区域；明确最后一个窗口关闭后 SSH、Agent、CLI 的状态，覆盖 Dock 重开窗口后 CLI 恢复和无窗口时的审批处理。
- [ ] 在可用的 macOS runner 上跑快速测试和可执行的 Electron / CLI 用例，尝试构建 arm64、x64 DMG，分别记录构建、实际启动、签名和公证状态。
- [ ] 有实机后补验安装、Gatekeeper、Keychain、中文输入、窗口重开和真实 shell。未验项保留；发布说明标明实际验证范围，构建成功不等同于实机通过。

## 8. 合入前验收

以下两项针对同一最终提交；rebase、冲突解决或公共接线变化后重跑。缺少任一必验平台的结果时，保留待验状态。

- [ ] Linux：`npm test`、`npm run typecheck`、`npm run test:e2e` 全绿；原生 Wayland 专项、AppImage 与 deb 安装产物验收通过。
- [ ] Windows：`npm test`、`npm run typecheck`、`npm run test:e2e` 全绿；原生窗口、PowerShell 与 NSIS 安装产物验收通过。
- [ ] 核对 macOS 自动化结果、已知限制与未验证项；将缺失的实机证据明确列为待验。
- [ ] 按实际支持范围更新 [README](../README.md)、[开发手册](development.md)、[用户指南](user-guide.md)、协作约定及 [CHANGELOG](../CHANGELOG.md) 的 Unreleased；清理[路线图](roadmap.md)中已完成的目标。
