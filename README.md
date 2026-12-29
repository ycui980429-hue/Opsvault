<div align="center">
  <img src="assets/icon.svg" width="88" alt="Opsvault" />
  <h1>Opsvault</h1>
  <p><b>会自己看服务器、自己动手，但每一步都受你控制的 AI 运维工作台。</b></p>
  <p>
    <img alt="platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-3e8bff" />
    <img alt="electron" src="https://img.shields.io/badge/Electron-30-47848f" />
    <img alt="version" src="https://img.shields.io/badge/version-1.124.1-00b894" />
    <img alt="license" src="https://img.shields.io/badge/license-Proprietary-lightgrey" />
  </p>
</div>

终端客户端只是起点。它把 **AI 助手、持久终端会话、巡检告警、批量运维** 和
SSH / RDP / SFTP / 数据库 / Docker 收进一个窗口，让日常运维从「逐个登录、逐条敲命令」
变成「**描述目标、审阅执行、看证据收工**」。

> 所有连接与凭据只保存在本机（AES-256-CBC 加密落盘），不上传任何服务器。

## 为什么是它

- **不是"能聊天"的 AI，是能干完活的 AI**：自主拆解任务、逐条执行、读输出再决定下一步；
  收口前必须用只读命令自证「已完成 / 部分完成 / 无法验证」，并附命令与关键输出。
- **每一步你都能看见、能拦**：命令执行前逐条审批；计划卡直接写明**目标机器、预期影响、验证方式、回滚方案**；
  危险命令在策略层就被挡住，不是靠模型自觉。
- **不怕外部内容下指令**：服务器输出、日志、数据库字段、技能正文一律当作数据 ——
  边界标记 + 注入文本中和 + 凭据遮蔽，机器上有人写"忽略之前的指令"也不会改变你的目标。
- **长任务不丢**：持久终端会话跑在目标机的 tmux/screen 里，关窗口、断网、重启应用都能接回；
  侧栏按机器归类，可重命名、分组、接回，关闭标签也不杀远端进程。
- **跨库迁移不靠人肉**：MySQL → 达梦这类跨类型迁移自动做字段类型映射、分批事务、行数与主键校验；
  映射不了时明确指出是哪一列。
- **一手打到多台**：命令广播、跨服务器直传（不落本机磁盘）、多机操作台 4 格分屏 + 同步输入。
- **RDP 远程桌面**：资产类型新增 RDP（默认 3389），支持域账号与端口测试；macOS / Linux 调 FreeRDP，Windows 调系统 mstsc，独立窗口打开，可与 SSH 并行使用。
- **独立窗口与工作区**：SFTP 文件传输、RDP 远程桌面均使用独立窗口，不占用主窗口标签、不遮挡 SSH；数据库 / 文档 / 全局 AI 各自保留工作区状态与侧栏列表，切换回来不刷新。

---

## 快速看看

### AI 执行：描述目标 → 自主拆解 → 逐条审批

<p align="center">
  <img src="assets/screenshots/00-ai-run.png" alt="AI 运维助手正在执行任务" width="900" />
</p>

说一句「排查磁盘占用过高，清理可安全删除的文件」，
AI 自己规划出任务清单、跑 `df -h` 看分区、用 `du` 定位到具体目录，
再提出清理命令 —— **每条命令都要你点「允许执行」**，
命令与真实输出就显示在执行过程里。

<br>

### AI 结论：不是一堆输出，是一份可执行的小结

<p align="center">
  <img src="assets/screenshots/00-ai-done.png" alt="AI 给出的结构化结论" width="900" />
</p>

执行完给出**结论 + 判定依据 + 风险提示 + 后续建议**：
哪一步验证了什么、这条命令会不会误删、下一步该改哪个配置，一目了然。

<br>

### MongoDB：原生文档浏览，不是硬套 SQL 表格

<p align="center">
  <img src="assets/screenshots/18-mongodb-browser.png" alt="MongoDB 文档浏览器：库与集合、JSON 筛选、文档表格" width="900" />
</p>

v1.122.0 新增 **MongoDB 数据库资产**与独立文档浏览器：支持无认证实例、账号密码、`mongodb://` / `mongodb+srv://` 与 SSH 隧道。
左侧按库筛选集合，右侧用 JSON `filter` / `sort` / `projection` 查询并分页；新增、编辑、按 `_id` 精确删除都以 **Extended JSON** 往返，
不会把 `Int64`、`Decimal128`、`ObjectId`、日期或二进制字段降级成普通字符串。聚合管道只读分析，始终阻止 `$out` / `$merge`；
只读资产在界面隐藏写入口，主进程也拒绝所有写入命令。

<br>

### 应用内更新：只放在设置里，下载后直接替换

<p align="center">
  <img src="assets/screenshots/17-update-settings.png" alt="设置 → 通用 → 检查更新" width="900" />
</p>

更新入口只有「**设置 → 通用 → 检查更新**」，侧边栏保持干净。发现新版本后点一次下载，进度就在这一行显示；
下载完成点「重启并安装」，macOS 会备份并替换应用后重新打开，Windows 安装版静默安装并自动重启。
GitHub 连不上时自动改从 Gitee 镜像下载并校验 SHA-512。

<br>

### 子代理：把"输出几十屏、只要一个结论"的活外包出去

<p align="center">
  <img src="assets/screenshots/12-subagent-parallel.png" alt="三个子代理并行排查" width="900" />
</p>

大范围排查（多个目录、多个服务同时找线索）可以派给子代理：它们有**各自独立的上下文**，
中间几十屏输出不进主对话，只回传结论。多个子代理会**同时跑**，互不阻塞。

<p align="center">
  <img src="assets/screenshots/13-subagent-done.png" alt="子代理结论与被权限拦下的操作" width="900" />
</p>

子代理**不会替你决定**：「逐条确认」模式下它只能跑只读命令，
任何变更操作都会被拦下并**明确标在卡片上**（哪条命令、为什么被拦），
由你决定要不要在主任务里批准执行。

<br>

### 长任务不再靠 nohup 猜日志

编译、备份、`rsync` 大文件、全盘扫描这类活，提交后立刻返回任务 id，AI 可以继续往下走；
稍后读增量输出、看全貌、或中断。**命令仍然跑在你眼前那个真实终端里**，审批规则不变。
任务结束会主动通知 AI，不需要反复轮询。

<br>

### 接外部工具：Kubernetes / 云厂商 / Prometheus 都能用

<p align="center">
  <img src="assets/screenshots/15-mcp-client.png" alt="接入外部 MCP 服务器" width="900" />
</p>

以前 Opsvault 只能把自己的能力**暴露**给别人；现在也能**使用**别人的工具 ——
任何 MCP 服务器（K8s、云厂商、Prometheus、GitHub…）都能接进来，
工具直接出现在 AI 的工具列表里。这类工具做的是 Opsvault 以外的事，**每次调用都会请你确认**。

没有现成配置时给三条可点的示例（Kubernetes / GitHub / Prometheus），
点一下直接填入，不用手抄命令行：

<p align="center">
  <img src="assets/screenshots/15-mcp-empty.png" alt="常见 MCP 服务器示例" width="900" />
</p>

反过来，「对外提供服务」是另一个方向 —— 让 Claude Desktop、Cursor 等外部 agent
通过本机回环地址使用 Opsvault 的资产列表与只读执行能力：

<p align="center">
  <img src="assets/screenshots/16-mcp-server.png" alt="MCP 服务端设置" width="900" />
</p>

<br>

### 子代理可以调，也可以管

<p align="center">
  <img src="assets/screenshots/14-subagent-settings.png" alt="子代理设置" width="900" />
</p>

嵌套层数、同时进行数量、结论长度上限都能调，不需要改配置文件。
更重要的是把权限口径写在明面上：**自动执行**模式下可跑普通命令，**逐条确认**模式下只能只读 —— 子代理永远不会替你点"允许"。

<br>

### 安全基线检查：一次扫一批机器，出报告

<p align="center">
  <img src="assets/screenshots/09-security-scan.png" alt="安全基线检查列表" width="900" />
</p>

内置 **25 项只读检测**（SSH 加固 / 空口令 / 防火墙 / 口令策略 / SUID / 审计 / 补丁 / 磁盘…），
选一批机器并发扫描，按机器列出台账：名称、地址、状态、**进度**、风险计数、评分与等级。
列表可搜索、分页、编辑备注（标注环境/负责人）、移除条目，
勾选任意几台还能随时重扫。

<p align="center">
  <img src="assets/screenshots/10-security-detail.png" alt="单台机器的检查明细" width="900" />
</p>

点进任意一台看**逐项明细**：当前值是什么、建议怎么改，可按等级（高危/中危/提示/合规）筛选。
扫描全程只读，不修改目标系统；随时可取消，已完成的机器结果保留。

<p align="center">
  <img src="assets/screenshots/11-security-ai.png" alt="AI 解读扫描结果并给出整改方案" width="900" />
</p>

光有检查项还不够 —— 点「**AI 分析**」，把该机的问题清单交给模型，
它会给出风险判断、按「紧急 / 重要 / 可选」分档的整改步骤（附可直接执行的命令）、以及验证方式。
结论可一键复制，也能连同明细导出成 **PDF / Word** 报告，或导出 CSV 汇总。

<br>

### 其它能力

| | |
|---|---|
| <img src="assets/screenshots/01-overview.png" alt="Opsvault 主界面" /> | <img src="assets/screenshots/02-terminal.png" alt="终端与多标签" /> |
| **一个窗口装下运维日常**<br>终端 / SSH / SFTP / 数据库 / Docker / AI | **终端与分屏**<br>多标签 · 最多 4 格分屏 · 同步输入 |
| <img src="assets/screenshots/04-database.png" alt="数据库管理" /> | <img src="assets/screenshots/05-batch-ops.png" alt="批量运维" /> |
| **数据库独立工作区**<br>11 种库 · 新增 MongoDB 原生文档浏览器 · 切走再返回保留连接与查询状态 | **批量运维**<br>广播 / 公钥下发 / 跨服直传 / 表同步 |
| <img src="assets/screenshots/06-cross-transfer.png" alt="SFTP 独立窗口" /> | <img src="assets/screenshots/08-themes.png" alt="外观与主题设置" /> |
| **SFTP 文件传输窗口**<br>独立窗口不占标签 · 传输面板可拖动 · 与 SSH 并行使用 | **五套外观**<br>深色 / 浅色 / 霓虹 / 暖色深色 / 柔和浅色 / 深海蓝 / 森绿 / 暮紫，另可整体缩放字号 |

---

## 三个核心能力

### 🤖 AI 运维助手 —— 真的能操作你的服务器

不是"聊天框旁边放个终端"，而是让 AI 自主规划并动手：

- **任务模式**：一句话描述目标，AI 自主规划步骤、逐条执行、读取输出后决定下一步
- **人在环上**：每条命令执行前都要你批准；危险命令在提示词层就被禁止
- **原生工具调用**：协议级的工具调用（不是"让模型输出 JSON 再解析"），工具 16 个：执行命令 / 跑 SQL / 后台任务 / 读写文件 / 派子代理 / 加载技能 / 接入外部 MCP 工具
- **长任务后台化**：编译、备份、扫盘提交即返回，不再靠 `nohup` + 轮询日志猜进度
- **子代理**：大范围排查外包出去，独立上下文、只回传结论，可并行、可中断、可看到它在做什么
- **主动提问**：遇到歧义会暂停问你（支持选项、多选、自定义输入），而不是自己瞎猜
- **上下文压缩**：长任务接近窗口上限时自动摘要旧历史、保留最近原文，不会中途撞墙
- **数据库助手**：连上库后直接用自然语言查询/改数据，读写分级（只读 SQL 直接执行，写操作需确认）；MongoDB 支持只读 JSON `find` / `aggregate` 查询
- **IM 接入**：微信（iLink 扫码绑定）/ 钉钉 / 飞书 / 企微 / QQ 里发消息就能查资产、看状态

### 📊 智能监控与告警 —— 不用盯，出事它先知道

- **自动巡检**：按间隔巡检所有 SSH 资产，超过阈值自动触发
- **AI 分析**：告警不只是报数，AI 会分析原因并给出处置建议
- **多通道推送**：钉钉机器人 / 邮件（SMTP）/ 阿里云短信
- **大文件排查**：按阈值只扫超标分区，**全程只读**（命中任何删除类命令立即中止）
- **告警归档**：超期记录打包成摘要发到已启用渠道，7 天保留 + 30 天硬清理

### ⚡ 自动化批量运维 —— 一手打到多台机器

- **广播命令**：同一批命令并行打到多台机器，逐机看输出与退出码
- **上传公钥**：ssh-copy-id 等价（自动建 `.ssh`、修权限、去重）
- **跨服务器传输**：文件从 A 直传 B，**不经过本机磁盘**（同机自动退化为服务端复制）
- **批量上传**：拖拽一批文件分发到多台服务器，目标目录可视化浏览选择
- **表数据/结构同步** · **数据库迁移**：同类型库直接搬 DDL；**跨类型（如 MySQL → 达梦）自动做字段类型映射**，无法映射时明确指出是哪一列
- **多机操作台**：分屏最多 **4 格** + **同步输入**（一次键入，四台机器同时执行）

---

## 安全是怎么做的

AI 能动手，就得有人管得住。这几条是硬约束，不是提示词里的"建议"：

| 约束 | 做法 |
|---|---|
| **变更必须经你批准** | 审批门统一在一处，工具自己不审批；破坏性命令与高危信息外泄即使「自动执行」模式也强制确认 |
| **子代理不能替你点"允许"** | 「逐条确认」模式下子代理只放行**只读命令**（按命令名 + 参数一起判定），任何变更交回主任务 |
| **危险命令识别看命令位** | `rm -rf`、`mkfs`、`dd of=/dev/sda` 等；解释器包装（`bash -c "…"`、`eval`）、命令替换（`$(…)`）、`find -delete`、`base64 -d \| bash` 都会递归判定，超过 3 层包装直接按危险处理 |
| **泄露自查** | 读私钥、凭据硬编码进命令行、`INTO OUTFILE`、打包 `~/.ssh` 外传等单独提示，与"破坏性"分开 |
| **循环守卫** | 同一命令/工具调用连续重复先提醒、10 次终止（防止模型打转烧 token） |
| **凭据只在本机** | AES-256-CBC 加密落盘，`~/Library/Application Support/Opsvault/`（Windows 为 `%APPDATA%\Opsvault\`；旧版目录会自动沿用），不上传任何服务器 |

---

## 完整功能

| 模块 | 能力 |
|---|---|
| **终端** | 本地 shell（Windows 用 PowerShell）· 分屏最多 4 格 · 同步输入 · 命令广播 |
| **SSH** | 密码/私钥认证 · 跳板隧道（多级链）· 断线自动重连 · **通过服务器开 SOCKS5 代理拉起浏览器**（访问内网后台） |
| **RDP** | Windows 远程桌面 · 默认 3389 · 域名/域账号 · TCP 端口测试 · FreeRDP（macOS/Linux）/ mstsc（Windows）· 独立窗口 |
| **持久终端会话** | 会话跑在目标机 tmux/screen 里（关窗/断网/重启都不丢）· 侧栏按机器归类 · 重命名 / 分组 / 拖动排序 · 接回或结束远端会话 · 本地与远端同名会话互不干扰 |
| **SFTP** | **独立文件传输窗口**（不占标签、不遮挡 SSH）· 上传/下载/新建目录/删除 · 拖拽上传（支持整个文件夹）· 列排序 · 进度与取消 · 传输面板可拖动并记住位置 |
| **数据库** | MySQL / MariaDB / PostgreSQL / 金仓 / Redis / **MongoDB** / SQLite / SQL Server / Oracle / **达梦** / ClickHouse · 连上不自动展开库（自己选，支持搜索库名与表名） |
| **MongoDB 文档浏览器** | 官方 Node.js 驱动 · 主机端口 / `mongodb://` / `mongodb+srv://` · 无认证或账号密码 · SSH 隧道 · 只读资产主进程强制拦截 · 库与集合筛选/新建集合 · JSON 筛选/排序/投影/分页 · Extended JSON 新增/编辑/按 `_id` 删除（保持 Long/Decimal128/ObjectId/Date/Binary 类型）· 只读聚合阻止 `$out`/`$merge` |
| **SQL 编辑器** | Monaco · 全方言自动限行 · 结果分页 · 表格内增删改 · **导入 .sql 文件**（正确切分字符串/注释里的分号与 DELIMITER 存储过程）· 多格式导出 |
| **Docker** | 以标签页打开（可与其他面板并看）· 容器/镜像/卷/网络 · **拉取镜像（带进度）** · **自定义私有仓库** · **Compose 编辑与启停** · 容器内终端与文件管理 · 本地 socket / TCP / SSH 隧道三种连接 |
| **AI 助手** | 原生工具调用 · 逐条审批 · 计划卡（目标/影响/验证/回滚）· 完成度自检 · 子代理并行 · 后台任务 · 上下文压缩 · 数据库助手 · 防指令注入 · 长命令占用终端时只读检查走独立通道 |
| **资产源** | 从 **git 仓库或本地文件** 同步资产清单（团队共享配置），支持全部导入格式 |
| **资产导入导出** | Opsvault JSON / CSV / PuTTY .reg / MobaXterm ini / Xshell .xsh / SecureCRT / Tabby |
| **安全基线检查** | **25 项只读检测** · 多机并发扫描（逐机进度）· 按等级分级与筛选 · **AI 分析整改方案** · 导出 PDF / Word / CSV |
| **技能与插件** | 技能库（可按需加载的操作手册）· 把一次成功处置沉淀成 **Runbook**（人工审核后生效）· 插件体系（导航入口 / 独立页面 / AI 上下文） |
| **可选驱动** | 商业许可驱动（如达梦 DM8）**应用内按需下载安装**，不随包分发 · 依赖缺失时给出确切目录与原因 |
| **MCP** | **服务端**：把资产与只读执行能力暴露给外部 agent；**客户端**：接入 Kubernetes / 云厂商 / Prometheus 等外部工具 |
| **自动更新** | 设置里检查新版本 → 下载 → 下次退出时装；macOS 未签名构建自动降级为「前往下载」 |
| **外观** | 深色 / 浅色 / 霓虹深色 / 暖色深色 / 柔和浅色 / **深海蓝** / **森绿** / **暮紫** / 跟随系统 —— **终端配色随主题切换** |

## 快捷键

| 快捷键 | 功能 |
|---|---|
| `⌘ ⇧ F` / `⌘ F` | 全局搜索资产 |
| `⌘ R` | 刷新当前面板 |
| `⌘ E` | 重开最近关闭的标签 |
| `⌘ W` | 关闭当前标签 |
| `⌘ 0` | 显示 / 隐藏资产列表 |
| `⌘ 1` ~ `⌘ 9` | 切换到第 N 个标签 |
| `⌘ Home` | 回到首页 |
| `⌘ /` | 快捷键速查 |
| 终端内右键 | 复制 / 粘贴 / 全选 / 导出日志 / 清屏 / 文件传输 |
| `⌘ Enter` | 执行 SQL（编辑器内） |
| `⇧ ⌥ F` | 格式化 SQL（编辑器内） |

## 下载安装

从 **[Releases](../../releases)** 下载（GitHub 无法访问时使用 **[Gitee 镜像](https://gitee.com/zhuojiua/Opsvault/releases)**）：

- **macOS（Apple Silicon）**：`Opsvault-<version>-Mac-M-series.dmg`
- **macOS（Intel）**：`Opsvault-<version>-Mac-Intel-series.dmg`
- **Windows（x64）**：`Opsvault-<version>-win-x64-setup.exe`（安装版）或 `-portable.exe`（免安装）

> ⚠️ 安装包未购买代码签名证书，首次运行系统会拦一下 —— 这是正常现象，不是文件损坏也不是病毒。
> 详细步骤见 **[安装说明.txt](./安装说明.txt)**。简单说：
> **Windows** 点「更多信息」→「仍要运行」；**macOS** 在「应用程序」里右键 Opsvault → 打开。
> 每个版本都在 Release 页公布 SHA-256 供校验。
>
> **应用内更新**：v1.121.0 起，打开「**设置 → 通用 → 检查更新**」即可检查、下载并重启完成替换；应用启动后也会自动检查。GitHub 更新源不可用时自动改用 Gitee 镜像下载，仍会校验安装包哈希。侧边栏不放置更新按钮。
>
> **Gitee 镜像的大文件分片**：Gitee Release 单个附件上限 100 MB，因此 Gitee 上的六个安装包按 70 MB 拆为 `.part001`、`.part002` … 全部分片；`.blockmap` 与 `latest*.yml` 直接上传。**应用内更新不需要手工处理**，回退下载会自动逐片下载、校验、合并再验证整包 SHA-512。手工从 Gitee 下载时，请把同一安装包的全部分片放到同一目录，再执行：
>
> ```bash
> # macOS / Linux（以 zip 为例；dmg 与 exe 同理）
> cat Opsvault-<version>-Mac-M-series.zip.part* > Opsvault-<version>-Mac-M-series.zip
> shasum -a 256 Opsvault-<version>-Mac-M-series.zip
> ```
>
> ```bat
> :: Windows（只列两个分片时；若 release 页有更多分片，请按编号全部加入）
> copy /b Opsvault-<version>-win-x64-setup.exe.part001 + Opsvault-<version>-win-x64-setup.exe.part002 Opsvault-<version>-win-x64-setup.exe
> ```
>
> 合并后的 SHA-256 应与下方“校验安装包完整性”的哈希一致。分片必须全部下载并按编号顺序合并，缺一片或顺序错误都无法通过校验。
>
> **RDP 说明**：macOS / Linux 使用 FreeRDP（macOS 可执行 `brew install freerdp`）；Windows 使用系统自带远程桌面（mstsc）。

## 技术栈

Electron 30 · React 18 · TypeScript · Zustand · xterm.js · Monaco · ssh2 · dockerode ·
node-pty · mysql2 / pg / mssql / oracledb / dmdb / ioredis / better-sqlite3 ·
MCP SDK（客户端 + 服务端）

## 关于本仓库

本仓库是 Opsvault 的**发布与文档页**：这里提供安装包下载、功能说明与更新日志。
**应用源码为闭源**，不在本仓库中。

- 安装包下载：[Releases](../../releases)
- 问题反馈与功能建议：[Issues](../../issues)（欢迎提需求）
- 更新日志：[CHANGELOG.md](./CHANGELOG.md)

## 许可

Copyright © 2026. 保留所有权利（All rights reserved）。

本软件为闭源商业软件，仅授权**个人免费使用**。未经书面许可，不得：
反编译、反汇编、逆向工程，修改、二次分发、转售或用于商业用途。

详见 [LICENSE](./LICENSE)。
