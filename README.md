# **Bespoke Life Mentor · 高定人生规划导师**

**拒绝在旧时代剧本里低效内卷——基于苏格拉底深度拷问（Grill-Me）的人生战略重塑与「一人 AI 军团操作系统」开源框架**

**作者（Author）**：[**G.E.M.Tao**](https://github.com/GEM08160119) ｜ **License**：[MIT](./LICENSE)

[English Documentation](./README_EN.md) ｜ [网页端一键主提示词](./prompts/master_prompt_zh.md) ｜ [Agent 技能包 (`SKILL.md`)](./skills/bespoke-life-mentor/SKILL.md) ｜ [脱敏实战全案](./examples/case_01_traditional_eng_to_global_micro_saas.md)

---

# **一、为什么 99% 的 AI 人生规划都是毫无价值的废话？**

当你向普通 AI 输入 *“请帮我做一份未来三年的人生与职业规划”* 时，通常会得到一堆礼貌、政治正确却毫无杀伤力的废话：*早睡早起、提高绩点、考证考研、润色简历、保持学习*。

这种规划之所以彻底失效，是因为它犯了三个致命错误：
1. **顺从你的逃避惯性**：大多数人嘴上说的“目标”（比如因为迷茫而盲目考研、盲目考证、下班机械刷课），本质上是**用战术上的勤奋掩盖战略上的恐惧**——普通 AI 只会顺着你的旧剧本帮你更高效地走向平庸。
2. **忽视你的「人格能量芯片」**：让一个极度讨厌人情扯皮、迷恋幕后搭精密系统的极客去当微商客服或天天开会撕逼的业务 PM，注定三分钟热度崩盘。
3. **停留在手工作坊时代**：身处 2026+ 前沿 AI Agent 时代，却还在按工业时代“单兵卖苦力时间”的假设排日程，完全没有构建 **7×24 小时自动运转的个人 AI 操作系统（1-Person AI OS）**。

**Bespoke Life Mentor（高定人生规划导师）** 正是为了彻底打破这一困局而生：它不迎合、不灌鸡汤、绝不一次性甩出冗长问卷，而是像顶级私人战略顾问一样**一次只追问一个决策死穴**，层层剥离伪装，直到为你量身锻造出一套**凭当前认知根本想象不到、上限极高且下限零破产风险（进可攻、退可守）**的人生重构方案。

---

# **二、核心方法论：五阶反惯性重构引擎**

```mermaid
flowchart TD
    A["阶段 1：数字痕迹暗线取证<br/>(对比口头目标 vs 真实动手天赋)"] --> B["阶段 2：单点分支苏格拉底拷问<br/>(一次一问：硬坐标 / 恐惧退路 / 人格能量芯片 / 信息半径)"]
    B --> C{"阶段 3：反平庸改良自检<br/>(是否仍被过去旧玩具框死？是否违背人格底色？)"}
    C -- "落入安全平庸陷阱" --> B
    C -- "击穿认知天花板" --> D["阶段 4：跨维度顶层设计 + 一人 AI 军团 OS<br/>(外科手术取舍 + 5大自动化模块 + 零黑话白话翻译)"]
    D --> E["阶段 5：商业证伪生死测试 & 量化闸门封存<br/>(ChatGPT 30秒否决线 + 进退双轨阶段止损闸 + 隐私隔离存档)"]
```

- **前置锁定「人格能量芯片」与「视野锁链」**：开场即识别你是*幕后系统架构控*、*实战交易猎人*、*内容影响力创作者*还是*高频破局探索者*，并诊断你是否正把硅谷级 AI 武器浪费在封闭的二手资讯局域网里。
- **零黑话降维翻译**：拒绝堆砌玄乎概念，所有高阶机制（如通用母机、单功能探针、跨语种程序化引流）均强制转化为一眼秒懂的大白话具体实例。
- **内置《商业证伪 5 维生死红线》**：拒绝自嗨套壳——凡是免费版 ChatGPT 聊天框 30 秒一句话能直接解决的伪需求一票否决，强制锚定“确定性计算 + 专业工程/学术格式 + 可视化交互 + 已验证公开搜索刚需”。
- **公私双层隐私硬隔离**：开源框架默认配置 `.gitignore` 保护的 `private_vault/` 私密保险箱，确保你的真实院校/雇主/导师等敏感底牌仅留本地，绝不意外泄露至公网。

---

# **三、三种开箱即用方式（1 分钟启动）**

- **方式 A：作为 AI Agent 技能安装（推荐｜支持 Antigravity / Claude Code / Cursor / Codex）**
  将本仓库下的 `skills/bespoke-life-mentor` 复制到你的全局或工作区技能目录：
  ```powershell
  # Antigravity 全局技能安装示例 (Windows PowerShell)
  Copy-Item -Recurse -Force ".\skills\bespoke-life-mentor" "$HOME\.gemini\config\skills\bespoke-life-mentor"
  ```
  安装后直接对 Agent 说：
  > `请启用 bespoke-life-mentor（配合 /grill-me 一次一问），彻底了解我但不要被过去的我限制，重新设计我的人生战略与一人 AI 操作系统。`

- **方式 B：网页端大模型直接对话（零配置｜支持 ChatGPT / Claude / Gemini）**
  直接打开 [prompts/master_prompt_zh.md](./prompts/master_prompt_zh.md)，复制其中的完整系统提示词发送给任意旗舰推理大模型，AI 将立即向你提出第 1 个深度诊断问题。

- **方式 C：套用标准化战略与复盘模板**
  直接使用 `templates/` 目录下的三套工业级结构化文档开展个人战略归档与月度冷酷审计。

---

# **四、仓库目录结构**

```text
bespoke-life-mentor/
├── skills/
│   └── bespoke-life-mentor/
│       └── SKILL.md                                    # 跨平台标准 Agent Skill 技能定义
├── prompts/
│   ├── master_prompt_zh.md                             # 中文网页端大模型单文件终极唤醒提示词
│   └── master_prompt_en.md                             # 英文网页端大模型单文件终极唤醒提示词
├── templates/
│   ├── 01_高定人生战略与一人AI系统蓝图模板.md           # 顶层定位、取舍清单、5部门 AI OS 与验证闸门模板
│   ├── 02_弹性冲刺开机手册与灵感冷冻箱模板.md           # 55小时弹性冲刺表、防三分钟热度3铁律与灵感冷冻箱
│   └── 03_商业证伪5维生死红线与闸门复盘协议.md          # ChatGPT 30秒否决卡 + 月度冷酷审计提示词
├── examples/
│   └── case_01_traditional_eng_to_global_micro_saas.md # 完整脱敏实战全案（传统工科大二 -> 全球微产品母机架构师）
├── private_vault/                                      # [已被 .gitignore 严格锁定] 存放你未脱敏的个人真实存档
├── README.md                                           # 中文项目主页
├── README_EN.md                                        # English Documentation
└── LICENSE                                             # MIT 开源许可证
```

---

# **五、作者与开源许可**

- **作者（Author）**：**G.E.M.Tao**（[@GEM08160119](https://github.com/GEM08160119)）
- **开源协议**：本项目基于 [MIT License](./LICENSE) 开源。如果你厌倦了千篇一律的鸡汤式规划，欢迎 Star & Fork 本项目，在本地建立属于你自己的 `private_vault/`，开启真正匹配你灵魂芯片的高定人生重构。
