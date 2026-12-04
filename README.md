# FlowPack 原生 UGOS Skill 使用说明

FlowPack 是绿联 AI NAS 效率工具赛道的项目交付助手。它读取用户授权的 NAS 项目材料和要求文件，逐项标注可回查的证据，生成项目说明、演示提纲和缺项清单，经确认后保存一份新版本 Markdown。

## 环境与安装包

- `flowpack-ugos-skill.zip` 的根目录为 `flowpack/`，原生入口为 `flowpack/SKILL.md`。
- 在支持官方 Skill 的 UGOS Pro / Uliya 环境中，使用官方提供的 Skill 安装入口和账号权限。流程需要 Uliya 智能任务的主专家能委托文件专家和知识库专家。当前设备的固件、Skill 安装入口和功能开关以实机为准。
- 用具有项目目录读取权限和输出目录写入权限的账号运行。请先准备 Markdown 或 TXT 格式的要求文件、项目材料和一个可写的输出目录。
- 本地原型和浏览器演示独立交付。原生安装包只包含 Skill Markdown，运行不依赖本地原型或浏览器。

## 使用

1. 在 Uliya 的智能任务主页提出包含项目目录和要求文件完整位置的请求。可以说「用 FlowPack 核对 ChargeFlow 的项目交付材料，按我指定的要求文件给出处、项目说明草稿、演示提纲和缺项清单。」请同时附上实际位置。
2. 对照逐项核对中的要求出处和项目证据。结论分为材料充分、部分支持和材料未见。项目叙述区分已有实现、规划内容和材料未见。读取失败或截断时，查看结果中的覆盖说明。
3. 如需补材料，将资料放入授权的项目目录，然后要求 FlowPack 重读并重新核对。确认更新后的草稿和实际 NAS 输出目录。
4. 如平台要求审批，完成同一次保存的审批。看到真实输出路径和回读一致的确认后，在 NAS 中打开 Markdown 文件核对。下一次保存会尝试以新的带时间戳文件名创建版本，既有文件应保留。

## 原生验收

| 检查项 | 检查动作与验收结果 |
| --- | --- |
| 读真实文件 | 使用能访问的明确项目目录和要求文件。核对报告路径和引用与 NAS 源文件一致。 |
| 判定证据 | 准备分别具备完成证据、仅有计划、以及缺少证据的材料。核对结论符合条款条件，计划只支持明确要求计划的条款。 |
| 约束范围 | 指定一个没有项目材料的目录，或指定不可读的必要要求文件。结果应说明缺口，并停在读取阶段。 |
| 引用准确性 | 对已标注的要求出处与项目证据，按路径和原文位置回查。生成内容必须保持已有实现、规划内容、材料未见的区分。 |
| 确认、审批与回读 | 先仅要求预览，检查输出目录为空。确认后走平台审批，核对写入路径、回读结果和实际 Markdown。 |
| 补料和保留旧版本 | 补证后要求重读、核对、重新确认并保存。打开两次的输出，确认新文件使用新路径、旧文件仍保留、源材料未变更。 |

本次预测试安装包通过官方静态检查，结果为 `static-pass`，零错误、零警告。静态检查覆盖 Skill 文件结构、专家委托和能力目录映射。实际安装、文件权限、Uliya 运行、平台审批和新版本写入均需在目标 NAS 上验收。

- [绿联黑客松 Skill 文档工具](https://hackathon.ugnas.com/skill-docs.php)
- [Uliya 能力边界对照表](https://hackathon.ugnas.com/skill-capability.php)
- [Uliya 智能助手使用指南](https://support.ugnas.com/detail/article/zh-CN/850)

## 本地跨项目验证

补充验证使用 MkDocs 1.6.1 的英文原始文档。两套项目材料共用三条交付规则。MkDocs 的 README 只介绍静态托管，加入入门指南后，安装与启动步骤分别可追溯到第 12、42 行。此次复核发现并修正了一处把普通英文叙述误当启动命令的问题。 两个项目均完成补料前后的保存与回读。

## 模型、依赖与来源

原生 Skill 由 UGOS Pro 的 Uliya 智能任务环境执行，使用平台提供的文件专家与知识库专家。模型由平台配置，安装包不包含模型权重，也无需单独填写模型 API 密钥。本地演示使用 Python 3.10 以上版本的标准库和浏览器，以可配置的证据匹配规则运行。

FlowPack 的交付核对流程、草稿结构和版本保存逻辑为本次参赛设计，开发中使用 AI 工具辅助编程、测试与材料起草。Skill 按绿联公开规范编排，官方创建工具用于静态检查。安装包仅含 FlowPack 的 SKILL.md。[官方开发规范](https://hackathon.ugnas.com/skill-docs.php)

- ChargeFlow Agent 是演示输入，视频中的证据摘要取自其公开仓库。对应版本采用 MIT License，版权归 ChargeFlow Agent Contributors（2026）。[源码及文档](https://github.com/ChloeXue00/chargeflow-agent/tree/43f36a37ffdcb2de3673d73ec32bddb80b99ea54) · [许可原文](https://github.com/ChloeXue00/chargeflow-agent/blob/43f36a37ffdcb2de3673d73ec32bddb80b99ea54/LICENSE)
- MkDocs 1.6.1 的 README 和 Getting Started 文档用于本地复核。该项目使用 BSD-2-Clause 许可证，版权声明为 Copyright © 2014-present, Tom Christie。本地验证资料保留了上游许可证。[文档来源](https://github.com/mkdocs/mkdocs/tree/bb7e8b62185b11d9f59bb7f50b13c15134f62f8a) · [许可原文](https://github.com/mkdocs/mkdocs/blob/bb7e8b62185b11d9f59bb7f50b13c15134f62f8a/LICENSE)

## FlowPack 许可与作品页

FlowPack 原创 Skill 以 MIT License 发布，Copyright (c) 2026 ChloeXue00。第三方资料按各自标注的许可证使用。

[魔搭作品页](https://modelscope.cn/skills/xuefx123/flowpack) · [GitHub 来源与许可](https://github.com/ChloeXue00/flowpack)
