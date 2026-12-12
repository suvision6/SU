# SU Core Skills Suite (v2 Public Clean Release)

跨 Agent 通用的 AIGC 影视制作五件套核心 Skill（已对齐 Seedance 2.5 与 2026-12 新一代生图/改图工作流），已清理系统隐藏文件与内部项目变更日志，不含任何本机绝对路径或私有信息，可直接安装导入或用于外部共享。

[下载最新正式版](https://github.com/suvision6/SU/releases/latest) · [全部历史版本](https://github.com/suvision6/SU/releases) · [版本管理](#版本管理)

## 包含组件

| Skill | 版本 | 职责 |
| :--- | :--- | :--- |
| `su-art` | v1.1.0 | 影视视觉风格、18% 灰 16:9 三栏人物资产、反打镜像重排、修图四分层纪律与可选行为声线母档 |
| `su-storyboard` | v4.2.0 | 六列导演分镜（正整秒时长、空间守恒、动作中断/提前反应/波浪错峰表演规范、MD/JSON/Excel 派生） |
| `su-image9` | v2.5.0 | 静态导演预演（白纸石墨 3x3 九宫格 + 复杂阵型写实关键帧先行双出口） |
| `su-previs` | v1.2.1 | 轻量动态预演与空间调度（语义导演规划与 3D 空间求解分离、静音零 UI 参考交接、完整离散 FOV 对照） |
| `su-prompt` | v2.9.0 | Seedance 2.5 视频结构化 Prompt 编译（眼部生命力、精简过渡、声线绑定、内容-焦段对齐、8°/57° 离散 FOV、逆光曝光锁与可选变形宽银幕路由） |

## 使用方式

- **整套导入 / 仓库发布**：直接使用本目录五个子文件夹。
- **单 Skill 压缩包导入**：各独立 `.zip` 均采用标准 `<skill-name>/SKILL.md` 根目录结构，可直接导入支持 Skill 压缩包的桌面或云端 Agent。

## 版本管理

- **主干**　`main` 只保留一套当前采用的 Skill，沿用固定目录更新。历史版本按 Tag 和 Release 查阅，不在主干复制 `v1/`、`v2/` 等目录。
- **版本号**　套件使用唯一 Tag，各 Skill 独立维护 `VERSION`。未变更的组件沿用原版本。每版的 [MANIFEST.json](MANIFEST.json) 记录组件组合，查看旧版时以对应 Tag 下的清单为准。
- **正式发布**　日常提交无需发版。正式发布时先核对目标提交和各组件版本，在 Release 草稿中附整包、单个 Skill 安装包、版本清单与 `SHA256SUMS.txt`。升级时说明差异和兼容性。逐文件比对安装包与源码，确认公开范围后发布，再核对 Tag、完整提交和附件摘要。已发布的 Tag 和附件保持不变，修正另发新版，不强推改写历史。
- **项目复用**　在制项目记录采用的套件 Tag 和完整提交 SHA。需要回退时优先恢复整套，单独回退某个 Skill 前先核对上下游约定。只有旧版需要持续独立修补时才维护对应的长期分支。

### 历史版本

| 套件 | 源码 | 说明 |
| --- | --- | --- |
| [v2](https://github.com/suvision6/SU/releases/tag/v2) | [4d7c4f9](https://github.com/suvision6/SU/tree/v2) | 更新美术、分镜、动态预演和视频提示词，九宫格预演保持 2.5.0。[查看差异](https://github.com/suvision6/SU/compare/v1...v2) |
| [v1](https://github.com/suvision6/SU/releases/tag/v1) | [e94586e](https://github.com/suvision6/SU/tree/v1) | 首次发布五个核心 Skill。 |
