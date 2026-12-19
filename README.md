# 闲鱼运营实验室 — 一人多店的效率工具（技术研究）

> 系列第 8 集配套仓库 · 一个人的全栈军火库。
> 系列配套仓库 · [EP1](https://github.com/cx08080088/local-ai-smart-router) · [EP2](https://github.com/cx08080088/local-llm-tuning) · [EP3](https://github.com/cx08080088/local-comfyui-pack) · [EP4](https://github.com/cx08080088/freechat-selfhosted) · [EP5](https://github.com/cx08080088/chili-fatloss-app)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-green) ![React](https://img.shields.io/badge/frontend-React-blue)

## 为什么写这个

一个人干一个运营团队的活：多账号管理、消息自动回复、自动发货、商品发布、后台看板。
技术栈 FastAPI + React + MySQL + Redis + Playwright。

**本仓库的立场**：这是技术研究与自用效率工具的架构整理，不是"教你开店赚钱"。
只讲系统设计思路，不提供任何绕过平台风控的实现细节。

## 核心能力

| 模块 | 能力（架构层） |
|---|---|
| 账号管理 | 多账号统一后台 |
| 消息回复 | 拍下/评价自动回复的设计实现 |
| 自动发货 | 出补发模块现状与增量方案 |
| 商品发布 | 商品采集 + 编辑同步 |
| 后台 | React 管理端 + 数据统计 |

## 文档

> 待补充：自动回复设计、出补发模块方案、商品采集验收清单（脱敏整理中）。

## 快速开始

```bash
# 参见 docs/ 下的部署/架构文档（整理中）
# 本仓库为技术配套包，聚焦架构思路与配置清单，不放完整业务源码。
```

## 隐私与脱敏

已做全量脱敏：真实域名、公网 IP、本机路径、账号凭据一律不入库。

## ⚠️ 合规与免责声明

- 本仓库内容**仅供技术研究与个人学习**，不构成任何商业运营建议。
- 项目涉及的平台/服务，其使用须遵守对应平台的服务条款与所在地法律法规。
- 作者不对任何因使用本仓库内容而产生的后果承担责任。
- 若你是平台方或权利方，认为内容不当，请提交 Issue，将及时处理。

## 系列导航（10 仓）

| 集 | 主题 | 仓库 |
|---|---|---|
| EP1 | 老显卡给大模型当前台 | [local-ai-smart-router](https://github.com/cx08080088/local-ai-smart-router) |
| EP2 | 主力机调优实录（35→71 tok/s） | [local-llm-tuning](https://github.com/cx08080088/local-llm-tuning) |
| EP3 | ComfyUI 出图不炸显存（8G 卡） | [local-comfyui-pack](https://github.com/cx08080088/local-comfyui-pack) |
| EP4 | 自建聊天 APP | [freechat-selfhosted](https://github.com/cx08080088/freechat-selfhosted) |
| EP5 | 给老婆做的减脂 APP · 一套代码跑 5 端 | [chili-fatloss-app](https://github.com/cx08080088/chili-fatloss-app) |
| EP6 | 自托管文件盘，替代网盘 | [self-hosted-file-manager](https://github.com/cx08080088/self-hosted-file-manager) |
| EP7 | 律所数字化 · 线索到立案全流程 | [legal-assistant-stack](https://github.com/cx08080088/legal-assistant-stack) |
| **EP8** | **闲鱼运营 · 自己当老板（本仓库）** | 本仓库 |
| EP9 | 自己搭建私域直播平台 | [private-live-stack](https://github.com/cx08080088/private-live-stack) |
| EP10 | 灵貂网络 · 赋能企业（企业网络底座） | [lynferret-enterprise](https://github.com/cx08080088/lynferret-enterprise) |

## License

[MIT](LICENSE) — 技术分享，合规使用。
