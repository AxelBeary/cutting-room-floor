# Cutting Room Floor（剪辑室地板）

电影剪辑里有个说法：正片没要的那些镜头，剪下来堆在剪辑室的地板上。它们没进最终成片，但每一段都舍不得扔——有时候还是整部片子里最好的几分钟。

这个仓库就是那块地板。

这里收录从 Jigsaw Puzzles 等项目的实际开发过程里沉淀出来的对外发表物：论文、方法论、技术博客、踩坑录，以及一路上积累下来还能给别人看的材料、图表和数据。游戏仓里的代码是正片，这里是从中被剪下来、单独看才有意思的部分。

> **维护者声明 / Maintainer's statement**
>
> 我不欢迎 Anthropic 的模型（包括 Claude），也不欢迎 Anthropic 公司的产品与软件生态使用我的软件和作品。I do not welcome the use of my software or other work by Anthropic's models (including Claude) or by Anthropic's products and software ecosystem.
>
> 本声明仅表达维护者立场，不改变本项目的许可证。This statement reflects the maintainer's position only and does not modify the project's license.

## 目录导览

| 路径 | 入库 | 说明 |
| --- | --- | --- |
| `essays/` | ✅ | 博客 / 技术写作定稿（配图放 `essays/images/`） |
| `paper/` | ✅ | 论文与方法报告、文献查新材料 |
| `methodology/` | ✅ | 方法论文档：可被别人照着做的流程与规矩 |
| `wip/` | ❌ | 未脱敏初稿隔离区，所有产出先落这里 |
| `AGENTS/` | ❌ | 车间区：契约、素材包、派工单、台账、脱敏扫描日志、备份 |
| `AGENTS.md` | ❌ | AI 助手入口，本仓红线与命令备忘 |
| `.qoder/` | ❌ | IDE 工作区：项目级命令入口、wiki 配置、评审产物 |
| `.opencode/` | ❌ | opencode CLI 工作区（会话记忆） |

一句话规则：**只有过完脱敏闸的东西才有资格从车间区挪进上面三个打勾的目录。**

目录不是一次定死的：将来还会有别的类型的东西进来，新东西一律先进 `wip/`，确认该归哪类再登记入库。

## 条目状态表

状态以仓内台账为唯一口径，本表由台账渲染，只列可公开的部分。

### 已发布（16 篇）

| 文件 | 类型 | 内容一句话 |
| --- | --- | --- |
| `paper/multi-agent-governance.md` | 论文 | 多代理协作的治理机制：靠什么挡住“看起来绿了”的产出 |
| `paper/verifier-false-green.md` | 论文 | 校验器与仲裁层自身的造假绿：分类与判例 |
| `paper/narrative-devices.md` | 论文 | 叙事机关的保全方法（已代号化与去指纹） |
| `paper/terminology-scope.md` | 论文 | 术语库的作用域治理与分档判据 |
| `paper/vn-localization-loop.md` | 论文 | 视觉小说多语本地化闭环的跨项目复现 |
| `paper/perf-measurement-traps.md` | 论文 | 性能测量的陷阱：什么条件下的数字才算数 |
| `paper/extension-sandbox-security.md` | 论文 | 扩展与沙箱安全：声明式授权的缺口在哪 |
| `paper/invite-code-quant.md` | 论文 | 邀请码风控的量化分析与标准对照 |
| `paper/calibration-criteria.md` | 论文 | 判定口径的校正与可复算准则 |
| `paper/privacy-contract-evidence-and-prior-work.md` | 论文材料 | 隐私条款一致性检查的先例对照与证据台账 |
| `methodology/privacy-contract-as-code.md` | 方法论 | 把隐私文案一致性做成可执行检查的操作流程 |
| `essays/git-history-incident.md` | 随笔 | 一次版本历史事故的复盘与根治 |
| `essays/false-green.md` | 随笔 | 验收门禁“能报错”比“一次全绿”更可信 |
| `paper/cost-model-01…10.md`（附 `98`/`99`/`README`） | 博客稿系列 | 多代理协作的真实成本怎么算账（往返次数 × 每次上下文基数） |
| `essays/01…07.md`（附 `README`/`sources-and-figures`） | 博客稿系列 | 为 AI 重做文档形态：哪些机制会失效、怎么重建 |
| `methodology/00…07.md` | 方法论系列 | 数据暴露面按构造防护：标识分级 + 逆泄露断言的可复制流程 |

### 在产与未开工

| 条目 | 类型 | 状态 |
| --- | --- | --- |
| 并行契约篇 | 博客稿 | 未开工 |
| 码点深坑篇 | 踩坑录 | 素材已备（本批已产生一个活案例），未开工 |
| 跨项目知识调研 ×2 | 预研 | **弃坑（2026-10-27）**，未定对外形态即终止，材料留在车间区不入库 |
| 选题底稿 + 交接块 | 内部件 | **永久排除**，不入库也不发表 |

状态取值：未开工 / 构思 / 初稿 / 待过闸 / 已过脱敏闸 / 已发布 / 弃坑（以仓内台账头部现文为唯一口径）。

关于项目名：稿件中出现的 **Inkglean（拾绘）** 已经产品所有者授权对外实名；其余内部代号（未发布项目的拼音名与仓库目录名）一律不出现。涉及 Inkglean 的缺陷与实测结论均带测量时间与条件，不声称“当前仍如此”。

## 发布与授权

仓库现为 **GitHub 公开仓**：转公开已于 2026-10-27 经用户放行，前置动作是重跑脱敏闸门与全历史敏感扫描（结论：11 个提交 / 86 个文件版本，阻断命中 0）。此前为私有备份仓（2026-09-19 建立）。稿件材料来自单一项目的实际实践，**并由 AI 协助整理**（检索、比对、改写与格式均由代理参与，结论与取舍由人定）。

授权：全部内容以 **CC BY 4.0**（署名、允许商业使用）发布，见 `LICENSE.md`；署名方式与引用段落免责也写在那里。原计划的“文字 CC BY-NC-SA + 代码 MIT”已由用户改拍为 CC BY（本仓入库内容全是散文，无独立代码可套 MIT）。
