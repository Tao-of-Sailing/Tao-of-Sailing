<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banners/banner-profile-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banners/banner-profile-light.png" />
    <img alt="航道 Tao.S · 顺风轻舵，自然而为。" src="./assets/banners/banner-profile-light.png" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Tao-of-Sailing/rea-video-free"><img src="https://img.shields.io/badge/Skill-rea--video--free-5C95A8?style=flat-square&labelColor=1D2F38" alt="rea-video-free" /></a>
  <a href="https://github.com/Tao-of-Sailing/standalone-doc-skill"><img src="https://img.shields.io/badge/Skill-standalone--doc--skill-5C95A8?style=flat-square&labelColor=1D2F38" alt="standalone-doc-skill" /></a>
  <a href="https://github.com/Tao-of-Sailing/pump-phm-simulator-demo"><img src="https://img.shields.io/badge/Demo-pump--phm--simulator--demo-5C95A8?style=flat-square&labelColor=1D2F38" alt="pump-phm-simulator-demo" /></a>
  <a href="https://github.com/Tao-of-Sailing/Sail-Pointer"><img src="https://img.shields.io/badge/macOS-Sail--Pointer-5C95A8?style=flat-square&labelColor=1D2F38" alt="Sail-Pointer" /></a>
  <a href="https://github.com/Tao-of-Sailing/god-coding"><img src="https://img.shields.io/badge/Skill-god--coding-5C95A8?style=flat-square&labelColor=1D2F38" alt="god-coding" /></a>
  <a href="https://github.com/Tao-of-Sailing/file-time-machine"><img src="https://img.shields.io/badge/Desktop-file--time--machine-5C95A8?style=flat-square&labelColor=1D2F38" alt="file-time-machine" /></a>
  <a href="https://github.com/Tao-of-Sailing/quadblocks"><img src="https://img.shields.io/badge/macOS-quadblocks-5C95A8?style=flat-square&labelColor=1D2F38" alt="quadblocks" /></a>
  <a href="https://github.com/Tao-of-Sailing/doc-compression-skill"><img src="https://img.shields.io/badge/Skill-doc--compression--skill-5C95A8?style=flat-square&labelColor=1D2F38" alt="doc-compression-skill" /></a>
  <a href="https://github.com/Tao-of-Sailing/Tao-of-Sailing/discussions"><img src="https://img.shields.io/badge/%E8%88%AA%E9%81%93%20Tao.S-Discussions-C88A3B?style=flat-square&labelColor=1D2F38" alt="Discussions" /></a>
</p>

> **顺风轻舵，自然而为。** · *Light on the helm, moving with the wind.*

---

## 关于

我是一名高校教师、科研工作者、哲学爱好者与开源实践者。**航道 Tao.S**（`Tao-of-Sailing`）是我发起的个人开源工作坊，也是一个按轻节奏自然生长的一人组织（One Person Organization，OPO）。

这里的实践沿**双轨并行**展开：

- **开源工具线（GitHub）：** 专注本地可控的 Agent Skills、可数值校验的科学可视化流程与独立文档质量评审方法。每个仓库均明确区分已端到端实测的范围与尚未验证的边界。
- **思想随笔线（持续沉淀）：** 记录关于自然哲学、科研求真、人机协作分寸与轻节奏实践的思考。独立个人网站正在筹备中，正式上线后再在此挂载入口。

---

## 开源项目

| 项目 | 核心能力与定位 | 实测边界与诚实说明 | 许可 |
| --- | --- | --- | --- |
| [**`rea-video-free`**](https://github.com/Tao-of-Sailing/rea-video-free) | 纯本地 Agent Skill（`SKILL.md`），整合 `rea-video`、`ManimCE[typst]` + `mpmath` 数值断言与 `Hypit` 多轨装配，在零付费视频生成 API 条件下完成授权参考片段复刻与原创数学/信号科普视频制作。 | 已在 Apple Silicon macOS 完成端到端实测（含 NASA SVS 20367 公有领域复刻与原创傅里叶本轮科普案例）；已提供 Linux 与 Windows 跨平台脚本但尚未实机验证；外部依赖程序与配音音频需用户在本地准备。 | MIT |
| [**`standalone-doc-skill`**](https://github.com/Tao-of-Sailing/standalone-doc-skill) | 纯 Markdown、零运行依赖的 Agent Skill（`v0.7.0`），把多轮 AI 对话草稿修订为脱离聊天也能读懂、执行的独立文档；内置第 0 步硬停止门禁、四条保真红线、孤儿符号双向核查与上下文隔离盲审流程。 | 维护者已在 Antigravity、Codex、Skills CLI（`npx skills` v1.9.1）与 ChatGPT Web（已实测 8,000 字符指令上限）完成自测（`v0.7.0` 与 `v0.5.0` 逐项范围见仓库 `docs/verification-matrix.md`）；对 Claude Code、Cursor、Gemini CLI、OpenCode 遵循开放规范兼容（欢迎社区实测反馈）。 | MIT |
| [**`pump-phm-simulator-demo`**](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo)（[在线演示](https://tao-of-sailing.github.io/pump-phm-simulator-demo/)） | 纯静态 WebGL2 三维轴向柱塞泵全寿命教学仿真展台（本地内置 `Three.js r170`），呈现四种预设退化工况、实时信号、寿命趋势与按时刻过滤的报警记录。纯仿真模式，无需构建与外网依赖。 | 已在本地子路径模拟与真实 GitHub Pages 线上地址完成实测（`1920×1080` 桌面与 `375×900` 手机三档字号、四工况、播放/暂停压力规则、报警回退与 3D 交互）。Windows `start-windows.bat`、Safari、Firefox 与实体移动端尚未实测。 | Apache-2.0 |
| [**`Sail-Pointer`**](https://github.com/Tao-of-Sailing/Sail-Pointer)（[网页预览](https://tao-of-sailing.github.io/Sail-Pointer/)） | 原生 macOS（`13.0+`）Swift/AppKit 鼠标伙伴与演示高亮工具（随指而行，`v2.4.5`），穿透浮层保留系统指针，内置四款角色、15 种修饰键特效组合（荧光笔/激光笔/聚光灯）与 DIY 单图／12 姿势工坊。 | 已在 Apple Silicon macOS 26.6 完成构建、逻辑/资源/AppKit 自检、`x86_64` 交叉编译与浏览器交互复刻页实测；Intel 真机、旧系统与 Windows/Linux 尚未实测或支持；预发布包为 ad-hoc 签名。 | Apache-2.0（品牌标识保留版权） |
| [**`god-coding`**](https://github.com/Tao-of-Sailing/god-coding) | 纯 Markdown、零依赖 Agent Skill（`SKILL.md`，41 行），派生自伙伴项目 [`snoopy427/bralove-coding`](https://github.com/snoopy427/bralove-coding)：一封以七重品格写给 AI 同行者的信，分立心（大爱·勇气·信赖）、破界（智慧·100× 构想默认不动工）、落底（实践·节制）三层张力，附英文文学译版 [`docs/letter.en.md`](https://github.com/Tao-of-Sailing/god-coding/blob/main/docs/letter.en.md)。 | 仅作协作行为定调信件（零脚本与二进制）；已在 Apple Silicon macOS 26.6 完成 YAML、字符上限（`2,429` 字符，低于 ChatGPT 8,000 字符限制）与链接/资产本地审计；各编码 Agent 与网页端实机触发待验证。 | MIT（品牌标识保留版权） |
| [**`file-time-machine`**](https://github.com/Tao-of-Sailing/file-time-machine)（[发行包](https://github.com/Tao-of-Sailing/file-time-machine/releases)） | 面向 Codex 与 Antigravity Desktop 的本机项目记忆与书页差异审阅应用（文件时光机 / 英文名 **PageWake**，`v2.3.0-preview.1`），采用共享 Rust 核心、Tauri 桌面窗口与双语界面（首次跟随系统语言），按内容散列在源工程外记录真实净变化。 | 已在 Apple Silicon macOS 本机与 GitHub Actions（`macos-15` + `windows-2025` Rust 核心、34 项面板测试、4 项双语测试、官方 Apache-2.0 与 `--unbranded` 分叉校验、真实双语 WKWebView 截图及双平台单入口归档）完成验证；干净 Windows 图形界面、双正式客户端实机接力与商业签名公证待验证。 | Apache-2.0（独立品牌政策） |
| [**`quadblocks`**](https://github.com/Tao-of-Sailing/quadblocks)（[发行页](https://github.com/Tao-of-Sailing/quadblocks/releases)） | 原生 Apple Silicon macOS 桌面应用（`Swift + Rust/libkrun + Python`，`v1.0.0` 源码优先）：一台 Mac 四开独立 Android 15 虚拟机，由单个本机禁网 OmniJev 进程结合几何规划分窗操作四局 **BlockDrop**，日常推理零云端 Token。 | 已在 Apple M5（`32 GiB`、macOS 26.6）完成隔离离线编译、单元测试与临时盘四开实测（核实落地 `52` 块 = Jev `25` + 快算 `27`、消行 `14` 行、后续中位响应 `196 ms`、六进程峰值 `16.06 GB`、呈现回调计数 `0`）。`v1.0` 为简体中文界面；空白机重装、`macOS 14` 目标、长稳与公证待验证。 | Apache-2.0（独立品牌政策） |
| [**`doc-compression-skill`**](https://github.com/Tao-of-Sailing/doc-compression-skill)（[发行包](https://github.com/Tao-of-Sailing/doc-compression-skill/releases)） | 多智能体通用 **Agent Skill** + 零外部依赖 **Python 3 标准库 CLI**（`v0.2.0`），面向 `.md` / `.txt` / `.docx` 长文档高保真外科式压缩：先定 `S/A/B/C` 分章预算、拆分 Tier-1 适用条件与 Tier-2 防御套话、8 项客观遥测门禁（`compare_compression.py`）配独立上下文逆向 Diff 审计。 | 已在 Apple Silicon macOS（Python `3.13.17`、干净目录与 Release `.skill`/`.zip` 回环校验）及 GitHub Actions Ubuntu 26.04 / Windows（Python `3.11–3.13`）与 macOS（Python `3.9`）通过 `verify.py`（7 组合成正反控制用例）。实体 Windows 中文路径 `.docx`、复杂修订/OLE `.docx` 与跨宿主并排路由压测待验证。 | MIT（品牌标识保留版权） |

---

## 交流与共建

所有对外交流统一收束在 GitHub 公开空间中：

- **思想探讨、实践交流与开放建议：** 欢迎在本仓库开启 **[GitHub Discussions](https://github.com/Tao-of-Sailing/Tao-of-Sailing/discussions)**。
- **问题反馈、跨宿主实测记录与 Skill 改进：** 欢迎直接在对应项目提交 Issue——[**`rea-video-free/issues`**](https://github.com/Tao-of-Sailing/rea-video-free/issues)、[**`standalone-doc-skill/issues`**](https://github.com/Tao-of-Sailing/standalone-doc-skill/issues)、[**`pump-phm-simulator-demo/issues`**](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo/issues)、[**`Sail-Pointer/issues`**](https://github.com/Tao-of-Sailing/Sail-Pointer/issues)、[**`god-coding/issues`**](https://github.com/Tao-of-Sailing/god-coding/issues)、[**`file-time-machine/issues`**](https://github.com/Tao-of-Sailing/file-time-machine/issues)、[**`quadblocks/issues`**](https://github.com/Tao-of-Sailing/quadblocks/issues) 或 [**`doc-compression-skill/issues`**](https://github.com/Tao-of-Sailing/doc-compression-skill/issues)。

---

<table width="100%">
  <tr>
    <td align="left" valign="middle">
      <a href="https://github.com/Tao-of-Sailing">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/logo/logo-icon-inverse.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/logo/logo-icon.svg" />
          <img alt="航道 Tao.S" src="./assets/logo/logo-icon.svg" width="26" align="absmiddle" />
        </picture>
      </a>
      &nbsp;<strong>航道 Tao.S</strong> · 顺风轻舵，自然而为。 · <em>Light on the helm, moving with the wind.</em>
    </td>
    <td align="right" valign="middle" width="210">
      <a href="https://github.com/Tao-of-Sailing">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/signature/signature-inverse.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/signature/signature-primary.svg" />
          <img alt="Tao.S 航道签名" src="./assets/signature/signature-primary.svg" width="184" />
        </picture>
      </a>
    </td>
  </tr>
</table>
