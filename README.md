# 操作系统原理课内实践 · 题目四：资源分配安全性与死锁状态辨析

> **小组**：第24组（罗晓川 2024611023、Gedkanok 2024951001、王俊超 2024611102）  
> **在线演示网址**：https://os-banker-group24.pages.dev  
> **GitHub 仓库地址**：https://github.com/EytleBB/os-banker-group24  
> **在线网页部署对应 Commit SHA**：`ef32401ab1a138be72f05af5ca89289e24c7de15`（完整最终提交 SHA 见提交说明与 `git rev-parse HEAD`）

## 一、研究问题与实验目标

本项目围绕经典**银行家算法（Banker's Algorithm）**与**死锁检测**机制，重点验证两个核心问题：

1. **银行家算法拒绝一次资源请求，是否表示系统已经死锁？**
2. **最大可能需求（`Max` / `Need`）与当前实际等待（`Actual Request`）分别影响什么判断？**

网页交互程序严格将**“安全性判定”**与**“实际死锁判定”**拆分为两个独立模块，直观区分 **安全（Safe）**、**不安全但当前尚未死锁（Unsafe, Not Deadlocked）** 与 **实际已经死锁（Actual Deadlock）** 三类状态，并支持同一请求的**直接分配 vs 银行家算法检查**双路径对照。

## 二、模型约束与三组预置案例

- **模型范围**：4 个进程（`P0–P3`）、3 类可重复使用资源（`A, B, C`），总量固定为 `Total = (7, 5, 6)`；非负整数，无资源抢占与系统故障。
- **守恒检查**：`∑Allocation + Available = Total` 且 `Need = Max - Allocation >= 0`。
- **扫描规则**：安全性检查每步按进程号 `P0 → P3` 顺序选中首个满足 `Need ≤ Work` 的未完成进程。
- **三组预置案例**：
  - **案例一（安全状态）**：`Available = (2, 2, 2)`，按 `P0 → P3` 扫描得到安全序列 `P1 → P0 → P2 → P3`（亦存在 `P1 → P2 → P0 → P3` 等其他安全序列）。
  - **双路径请求**：在案例一中令 `P0` 发起 `Request_0 = (1, 1, 1)`。银行家算法试分配后 `Available' = (1, 1, 1)` 无安全序列，**拒绝并回滚**至原状态；直接分配则进入不安全状态。
  - **案例二（不安全但当前尚未死锁）**：`Available = (1, 1, 1)`，无安全序列，但 `P0/P2/P3` 未阻塞且 `P1` 的当前实际请求 `(1, 0, 1) <= Available` 可立即推进；释放 `P0` 资源后可恢复安全状态。
  - **案例三（实际已经死锁）**：保持与案例二完全相同的 `Allocation / Max / Available`，仅将四进程的实际请求设为 `P0:(2,0,0), P1:(0,2,0), P2:(0,0,2), P3:(2,0,0)`，全部超过 `Available` 且无法推进，形成实际死锁。

## 三、仓库目录结构

```text
.
├── index.html                           # 单文件交互式演示网页（零构建依赖）
├── README.md                            # 项目说明、分工、运行与部署指南
├── docs/                                # 模型交互、实验记录、人工核对与小组报告
│   ├── llm_interactions.md              # 3 段大模型关键对话与独立核验
│   ├── manual_verification.md           # 实验记录模板、案例一与双路径人工分步核对表
│   ├── 个人初始假设_罗晓川.md            # 成员初始假设留档（2024611023）
│   ├── 个人初始假设_Gedkanok.md         # 成员初始假设留档（2024951001）
│   ├── 个人初始假设_王俊超.md            # 成员初始假设留档（2024611102）
│   └── group_report.md                  # 4–6 页小组报告
├── evidence/                            # 网页导出的 JSON 原始输出与关键状态截图
│   ├── banker_case1_safe.json
│   ├── banker_case2_unsafe_not_deadlock.json
│   ├── banker_case2_after_P0_release.json
│   ├── banker_case3_actual_deadlock.json
│   ├── banker_dual_path_P0_111.json
│   └── screenshots/
│       ├── 01_case1_safe_and_trace.png
│       ├── 02_case1_dual_path_P0_111.png
│       ├── 03a_case2_unsafe_not_deadlock.png
│       ├── 03b_case2_after_P0_release.png
│       └── 04_case3_actual_deadlock.png
└── individual/                          # （后续补充）各成员个人分析（半页至一页）
```

## 四、依赖说明、本地运行与复现步骤

- **运行依赖说明**：本项目为纯静态前端单文件应用，**无任何本地 Node.js / Python / 构建工具链及第三方包安装依赖**，核心算法、状态校验与 JSON 导出全部由浏览器原生 ES6+ JavaScript 完成；页面样式与字体通过 `index.html` 头部引用 Tailwind CSS CDN 与 Google Fonts CDN（若在完全断网环境下打开，核心交互逻辑与状态运算仍可正常运行）。
- **本地启动方式**：
  1. **直接打开**：双击根目录下的 `index.html`，在现代浏览器（Chrome / Edge / Firefox / Safari）中即可完整交互。
  2. **本地静态服务器运行（推荐）**：
     ```bash
     python3 -m http.server 8080
     ```
     然后在浏览器访问 `http://localhost:8080`。

> **模拟边界说明**：本程序在浏览器内存中执行离散状态模拟，用于算法机制与状态轨迹验证；不涉及真实操作系统内核调度、动态进程创建或硬件中断。

## 五、Cloudflare Pages 部署方法

1. 将本仓库推送至 GitHub（确保 `index.html` 位于仓库根目录）。
2. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → 进入 **Workers & Pages** → 点击 **Create** → 选择 **Pages** → **Connect to Git**。
3. 选中本 GitHub 仓库，构建配置按静态站点填写：
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`（根目录）
4. 点击 **Save and Deploy**，等待约 20–30 秒即可获得可公开访问的 `*.pages.dev` 演示网址；此后每次 `git push` 将自动更新线上版本。

## 六、小组成员与分工说明（3 人组调整版）

> 按任务书要求，结合本组 3 人实际人数调整分工如下：

| 成员 | 学号 | 主要职责 | 对应成果与证据 |
| :--- | :---: | :--- | :--- |
| **罗晓川** | `2024611023` | 模型规则定义、核心算法与交互网页开发、Cloudflare 部署、数据校验与打包 | `index.html`、`README.md`、在线演示网址、GitHub 仓库、JSON 证据与个人分析 |
| **Gedkanok** | `2024951001` | 大模型关键交互记录与核验、人工推演核对表、小组报告与演示 PPT | `llm_interactions.md`、`manual_verification.md`、小组报告、演示 PPT 与个人分析 |
| **王俊超** | `2024611102` | 课堂 5–8 分钟现场演示、全流程轨迹复核与答辩汇报 | 现场演示、原理与状态轨迹讲解、逐字演讲稿与个人分析 |

## 七、参考资料

- 《Linux 操作系统实验教程》
- 《操作系统原理》课程理论教材
