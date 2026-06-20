<div align="center">

<img src="assets/banner.svg" alt="test-audit — AI 写代码,/test-audit 来把关" width="800">

<br/>

[![GitHub Stars](https://img.shields.io/github/stars/gtskevin/test-audit-skill?style=for-the-badge&logo=github)](https://github.com/gtskevin/test-audit-skill/stargazer)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-7c3aed?style=for-the-badge)](#快速开始)
[![Codex](https://img.shields.io/badge/Codex-skill-4990e5?style=for-the-badge)](#快速开始)

[English](README.md) · **简体中文**

</div>

> [!NOTE]
> **这是给谁用的?** 你靠和 AI 聊天把自己的想法做成产品——没学过编程,更没学过测试。所以当 AI 说"完成了 ✅"的时候,你没办法知道:它有没有悄悄改坏别的地方?会不会丢用户的数据?`/test-audit` 补上这一环:让 AI 审查自己刚写的改动,把该测的测了,然后用大白话告诉你——**哪里可以放心、哪里还有风险、下一步做什么**。

## 30 秒了解它

装一次,以后每次 AI 做完功能,你输入一条命令——`/test-audit`——拿回一份报告:

1. **一句话结论** — 可以放心用 / 可以用但要跟进 / 发现了 bug
2. **这次查过了什么** — 大白话("折扣价会正确重算")
3. **什么*没*查到、为什么** — 诚实写明,以及该由谁来查
4. **你的下一步** — 收尾前最值得做的那一件事

> 📖 **把它想成装修验收师。** 施工队(你的 AI)说"完工了"。验收师拿着清单逐项走一遍,给你一份报告:这几间合格,这几间没查到,这里要先修。你不需要懂水电,也能照着报告做决定。

## 亮点

| | 特性 | 对你意味着什么 |
|---|------|--------------|
| 🧠 | **不需要任何测试知识** | 测什么、怎么测、测多深——这些判断它替你做,你只看结论 |
| 📋 | **大白话报告** | 给不看代码的人的结论,不是给程序员的黑话墙 |
| 🛡️ | **专抓 AI 的"假完工"** | AI 只看了半个工作区就说"没问题"?跨服务的改动本地根本测不到?这些假绿灯见一个抓一个,并且明确标注 |
| 🔬 | **危险地带查两遍** | 碰到登录、支付、用户数据的改动,测试全绿后再对抗性复查一轮:"肯定还有个 bug 藏着——找出来" |
| 📚 | **越用越懂你的项目** | 复现过的失败模式会被记进踩坑表——这个 skill 对*你这类项目*会越来越聪明 |

## 快速开始

> ⏱️ 一句话安装,一条命令运行。不用配置,不用搭测试,不用写代码。

### 方式一:告诉你的 AI(推荐)

把这句话发给你的 AI 工具:

| 平台 | 复制这句话发给你的 AI |
|------|---------------------|
| **Claude Code** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **OpenAI Codex** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **Gemini CLI** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **Cursor** | 下载 `skill.md`,放入 `.cursor/rules/` 引用 |
| **Windsurf** | 下载 `skill.md`,放入 `.windsurf/rules/` 引用 |
| **其他 AI** | 把 `skill.md` 内容粘贴进你的 AI 的自定义指令 / 规则目录 |

> 💡 **从没开过终端?** 不需要开。打开你的 AI 工具,粘贴上面的命令,AI 自己装好。以后每当 AI 写完一个功能,输入 `/test-audit`,读报告就行。

### 方式二:手动安装

<details>
<summary>Claude Code</summary>

```bash
mkdir -p ~/.claude/skills/test-audit
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/skill.md -o ~/.claude/skills/test-audit/skill.md
# 可选 — 9 场景行为评估提示词套件
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/test-prompts.json -o ~/.claude/skills/test-audit/test-prompts.json
```
</details>

<details>
<summary>OpenAI Codex</summary>

```bash
mkdir -p ~/.codex/skills/test-audit
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/skill.md -o ~/.codex/skills/test-audit/skill.md
# 可选 — 9 场景行为评估提示词套件
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/test-prompts.json -o ~/.codex/skills/test-audit/test-prompts.json
```
</details>

## 你会拿回什么

`/test-audit` 跑完,你会得到一份这样的紧凑报告:

```
结论:✅ 可提交,带跟进项 — 发现 1 个 bug,1 条假设待确认

覆盖地图
  [behavior] 打开支付弹窗时促销价重算
             (tests/test_promo.py::test_refresh_on_dialog_open)
  [behavior] 已付款项目不会被应用锁定价
  [guard]    支付回调 URL 常量未被改动(源码级断言 —
             回调路径没有行为级测试)

未覆盖 + 原因
  • 真实支付往返          → 归测试环境支付 smoke 管
  • nginx 超时链 180s→300s → 归 scripts/prod-config-check.sh 管

下一步验证
  部署前在测试环境跑 scripts/release-smoke-test.sh。

待确认假设
  1. 假设准入门槛校验的是折前金额
  2. 假设状态 "05" 是拒绝而非成功(依据事故文档)

发现的 bug
  api/promo.py:88 — 重新登录后价格锁读到的是过期缓存。
```

读它只要 30 秒:第一行告诉你是否安全;中间告诉你哪些被证实了;底部告诉你下一步做那一件事——"待确认假设"部分列出它不得不猜的业务规则,猜的方式是**你不看代码也能回答的问题**("门槛该校验折前还是折后金额?")。

## 工作原理

一遍过,六步,全程不反问你:

```
① 找到改了什么 → ② 摸清项目的测试环境 → ③ 看哪些已测过
→ ④ 补上缺的测试 → ⑤ 运行(顺带找 bug)→ ⑥ 大白话报告
```

几个值得知道的行为:

- **复用你项目已有的东西。** 你的 AI 之前搭的测试框架(pytest、Jest……)直接用。绝不装新工具;如果测试环境本身是坏的,它会直说,而不是装模作样。
- **查整个工作区,不只查显眼的那个文件夹。** 很多项目其实是几个 git 仓库并排放着;只查第一个的工具会给你假"没事"。这个不会。
- **危险改动不信任自己。** 碰到登录、支付、权限、删数据的改动,审查加倍——包括一个没看过原作者推理过程的独立复查。
- **它做不到的事会明说。** 像"两台服务器之间的真实对话"这种本地测试证明不了的事,报告不会藏着,而是写明"未覆盖",并告诉你项目里哪个已有脚本/检查该管这件事。

<details>
<summary><b>引擎盖下(给技术好奇者)</b></summary>

**风险定深度:**

| 风险 | 例子 | 深度 |
|------|------|------|
| **高** | 鉴权、权限、数据隔离、支付、破坏性操作 | 全分支 + 边界 + 错误路径 |
| **中** | API 端点、DB 操作、用户可见逻辑 | 主路径 + 1-2 边界 + 错误路径 |
| **低** | helper、格式化、内部工具 | 主路径 + 1 个边界 |

**预期值必须有出处。** 契约语义(状态码含义、跨服务字段、支付结果)的断言必须引用外部来源——API 文档、设计文档、事故复盘——而不是实现当前返回什么。这条纪律专治"测试作者把代码作者的 bug 合法化"。

**[behavior] vs [guard]:** `[behavior]` = 代码真的执行了,输出被断言。`[guard]` = 源码级断言,只证明某个模式还在——更弱(抓不住忘记适配新签名的新调用方),所以永远显式标注。

**独立审计者:** 高风险改动派发全新 subagent *去作者化*审计——只给 diff、文件路径、契约文档,不给原会话的推理。它和原作者结论不一致的地方,就是信号。

**证伪 pass:** 高风险改动测试全绿后,按四风险类(时序/契约语义/数据边界/配置环境)对抗性复读。

完整判断框架(测试类型选择矩阵、重试纪律、踩坑表)见 [`skill.md`](skill.md)。
</details>

## 为什么用它,而不是……

| 替代方案 | 它做什么 | test-audit 多给了什么 |
|---------|---------|---------------------|
| 直接让 AI"加测试" | 写*一些*测试,反问*你*用什么框架、测多深,报告"完成 ✅" | 这些决定它自己拍板——并且报告哪些**没**覆盖,而不只是测了什么 |
| 覆盖率工具(`pytest-cov`、`istanbul`) | 度量哪些行被*执行过* | 执行过 ≠ 真的验证过。test-audit 按风险打关键路径,并标注每项检查有多强 |
| 找个测试工程师 / 找朋友帮忙 | 可用的最好判断力 | 稀缺、慢、通常被跳过。test-audit 是随叫随到的第一道关——并且列出自己的假设,让人只审要紧的 |

**诚实的边界**(每份报告都会声明,不是只在这里说):它只能证明本地测试能证明的事——跨服务器流程、真实支付通道、浏览器渲染都会列入*未覆盖*并指名所有者。它发现并报告 bug,但单靠自己拦不住一次坏部署。"可提交" ≠ "可部署"——报告永远会指向下一道检查。

## FAQ

<details>
<summary>我完全不会编程,真的能用吗?</summary>

能——它就是为这种人做的。安装是给 AI 发一句话;运行是输入一条命令(`/test-audit`);报告写出来是给人照着行动的,不是给程序员解析的。你要做的唯一"技术活"是读一句话结论,然后决定继续,还是把发现的问题丢回给 AI 修。
</details>

<details>
<summary>它会动我项目里的代码吗?</summary>

不会。它只读取你的改动、新增测试文件;你的业务代码一行不动。发现 bug 时它*报告*并附修复建议——绝不擅自动手改。
</details>

<details>
<summary>要额外花钱吗?</summary>

没有单独的服务或订阅。它运行在你已有的 AI 代理(Claude Code、Codex……)里面,消耗的就是你现有套餐的用量,和代理做的其他任务一样。
</details>

<details>
<summary>需要有现成的测试吗?</summary>

不需要。项目已有测试就复用并遵循已有模式;没有就先搭一个最小的、验证过的基座。无论哪种,它都会先确认测试环境真的能跑再写第一条测试——坏设施上的"通过"比没测试更糟。
</details>

<details>
<summary>我的项目是 Python / JavaScript /……,支持吗?</summary>

设计上框架无关:它读你的项目来发现框架(pytest、Jest、Vitest……)并直接采用。测试类型跟着代码性质走——纯逻辑用单测、API 和数据库用集成、UI 逻辑用交互测试。
</details>

<details>
<summary>如果它在我的代码里发现 bug 呢?</summary>

记录、跳过那条、继续查其余,最后统一列出所有 bug(位置、问题、建议)。还会扫描同类问题——发现一处,批量排查。然后你把清单丢给 AI 修就行。
</details>

<details>
<summary>它能跑 E2E 或浏览器测试吗?</summary>

不能——这是设计决定。本地测试证明不了跨服务器或浏览器里的流程。与其伪造信心,这类项都会进报告的"未覆盖"层,并指名归谁管(你的 smoke 脚本、E2E 工具,或测试服务器上的一次手动检查)。
</details>

<details>
<summary>它怎么随时间变强?</summary>

内置飞轮:一次运行命中同一个*新*失败模式两次,就往踩坑表加一行(路由顺序陷阱、schema 不匹配……)——skill 里编码的判断力随真实使用增长。
</details>

## 参与贡献

最有价值的贡献不是代码,而是一个**真实的失败模式**。如果 `/test-audit` 在你的项目里命中同一个新坑两次,这个模式就该进 skill 的踩坑表。见 [CONTRIBUTING.md](CONTRIBUTING.md)(英文)。

<details>
<summary>演进历程</summary>

- **v2.2.1**(2026-08-15)— token 减肥:被部署门调用时跳过冗余的独立审计派发;其余行为零变化
- **v2.2**(2026-08-15)— 专家差距弥补:高风险改动证伪 pass、待确认假设层、验证资产盘点、去作者化独立审计者
- **v2.1**(2026-08-15)— 覆盖诚实化:多仓库假绿灯守卫、跨服务边界检测、预期值出处纪律、四层报告
- **v2.0** — 自治测试专家 + 失败模式编码

完整变更日志:[CHANGELOG.md](CHANGELOG.md) · 维护者文档:[MAINTAINING.md](MAINTAINING.md)
</details>

---

由 vibe coder 打造,为 vibe coder 服务——[`skill.md`](skill.md) 里的每一条规则都追溯自一个真实上线产品里真实发生过的失败。如果 `/test-audit` 帮你躲过一次坏发布,点个 ⭐ 能帮其他非技术建造者找到它。

[English](README.md) · [简体中文](README.zh-CN.md)
