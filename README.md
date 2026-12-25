# Asukahimi

游戏系统与技术策划（5 年）｜专注 **UE5 研发管线 / 音频与环境体系 / AI 工具链工程**。

## 精选项目

### 公开仓库（`AGPL-3.0`）

| 仓库 | 说明 |
| :--- | :--- |
| [ue5-mobile-pipeline-gate](https://github.com/Asukahimi/ue5-mobile-pipeline-gate) | 数据驱动的 UE5 移动端分档与资产合规门禁插件（规则引擎解耦、离线单测、安全 Auto-Fix、`DefaultDeviceProfiles.ini` 自动编译与 Headless `-NullRHI` CI 阻断） |
| [ue5-wwise-audio-plugin](https://github.com/Asukahimi/ue5-wwise-audio-plugin) | 零第三方依赖直连 WAAPI HTTP (`8090`) 的 UE5 编辑器音频管线插件（兼容 Wwise 2026+、双语可视化控制台、协议抽象与 Mock 单测） |
| [krea2-pose-tool](https://github.com/Asukahimi/krea2-pose-tool) | 面向 Krea2 的轻量姿态辅助与 Prompt 结构化工具 |

### 私有架构说明（代码不公开）

- **`text-audio-pipeline`**（私有仓库）：跨语言文本与音效资源生产/校验管线（脱敏架构与量级：**34,733** 条本地化文本、**6** 种语言交付、**198** 张校验表、**7.8 万+** 条音效总表）。为防止生产脚本被未经授权复用，仅保留私库，不公开实现代码。

---

## 其他公开工具

- [krea2-lora-train](https://github.com/Asukahimi/krea2-lora-train) — Krea2 LoRA 训练脚本集
- [dsh-computer-use](https://github.com/Asukahimi/dsh-computer-use) — 桌面操控 MCP 插件（Node → PowerShell base64 JSON 安全传参）
- [dsh-nier-theme](https://github.com/Asukahimi/dsh-nier-theme) / [dsh-quote](https://github.com/Asukahimi/dsh-quote) — 终端/界面主题与扩展
- [h3-idle-loop](https://github.com/Asukahimi/h3-idle-loop) — 待机循环视频工作流脚本

## License

所有公开仓库均统一采用 **GNU Affero General Public License v3.0 (`AGPL-3.0`)**。
