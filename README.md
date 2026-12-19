---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 057a626b3770b3145d101e588e5553fd_5f64bee6fbd811f19c36525400075d61
    ReservedCode1: pCrWSVzCLdCb3FxDASisIE9VU/hKQoxK9z1nAaBhRh/BtLun6I2GbZYGLNX+uy9RwKSNhfDpkQrtPhV6p37D3sdZOLHZ6gkbcmrNC0KeCT8zusgoV0NM6R1SaCH8GgXyiWEDGYz0Uhce54Z7op77l768OnohLiF3jqkYgp1jjjDmVuIIO68K24Z9S1U=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 057a626b3770b3145d101e588e5553fd_5f64bee6fbd811f19c36525400075d61
    ReservedCode2: pCrWSVzCLdCb3FxDASisIE9VU/hKQoxK9z1nAaBhRh/BtLun6I2GbZYGLNX+uy9RwKSNhfDpkQrtPhV6p37D3sdZOLHZ6gkbcmrNC0KeCT8zusgoV0NM6R1SaCH8GgXyiWEDGYz0Uhce54Z7op77l768OnohLiF3jqkYgp1jjjDmVuIIO68K24Z9S1U=
---

# social-hook-writer

一个用于写社媒标题与开头钩子的 Agent Skill。内含 91 条经市场验证的钩子句式、9 大结构公式和三个领域的成品示例。

解决一个问题：**你有一堆内容，但没人点开。**

## 它做什么

- 把选题/素材转成可套用的开头钩子
- 按内容形态自动匹配结构骨架
- 一次给 3-5 个跨骨架版本，而不是一条「金句」
- 给出自检清单，避免写出正确的废话

支持平台：X / 推特、小红书、公众号、LinkedIn、YouTube。

## 安装

### Claude Code / 支持 Agent Skills 的客户端

把整个目录放进 skills 目录：

```bash
git clone <repo-url> ~/.claude/skills/social-hook-writer
```

目录名即技能名，`SKILL.md` 的 frontmatter 提供 `name` 与 `description`，客户端据此决定何时自动加载。

### 其他支持 SKILL.md 规范的 Agent

放到该 Agent 的技能根目录下即可，无需额外配置。目录结构保持原样，`references/` 为运行时按需读取的参考文件。

## 目录结构

```
social-hook-writer/
├── SKILL.md                     # 主技能文件：公式、流程、速查表、质量红线
├── examples.md                  # 三个领域的成品示例与推导过程
├── README.md
├── LICENSE
└── references/
    ├── hooks-library.md         # 91 条钩子句式（全中文，含占位符）
    └── formulas.md              # 九大骨架详解：结构/机制/模板/好坏例
```

## 核心逻辑

所有有效钩子共享同一骨架：

```
[具体数字 / 具体限制] + [稀缺动作] + [结果承诺]
```

三要素至少占两个，缺两个以上基本无效。

九大骨架速查：

| 编号 | 骨架 | 中文句式 | 心理机制 |
|---|---|---|---|
| 1 | Exact | 精确到 X 的 Y，直接抄 | 稀缺性 |
| 2 | How | 我怎么把 A 做成 B | 过程好奇 |
| 3 | Stop | 别再做 X 了 | 纠错冲动 |
| 4 | Nobody talks about | 没人谈 X 的那一面 | 信息差 |
| 5 | I did the hard work | 我花了 X 时间做了 Y | 替代性劳动 |
| 6 | N 个 | N 个 X，第 K 个最有用 | 清单承诺 |
| 7 | Before vs after | 前后对比：X 天发生了什么 | 变化可视化 |
| 8 | 借势 | X 说了一句反常识的 | 权威转移 |
| 9 | Free / 0 成本 | 免费，比付费的好用 | 白嫖本能 |

## 使用示例

问 Agent：

> 帮我想三个标题：我写了一个回测框架，跑了 3 年数据，40 个策略只有 2 个在样本外活着。

预期输出形如：

```
[版本 A · 骨架 5 实证型]
我用 3 年数据跑了 40 个策略，只有 2 个在样本外还活着
——数字 + 淘汰率，诚实感强

[版本 B · 骨架 4 信息差型]
没有人告诉你：回测最骗人的地方，是它只对过去有效
——反共识，勾「我是不是也被骗了」

[版本 C · 骨架 7 对比型]
样本内年化 38% vs 样本外 -6%，差的不是策略，是这 4 次估算错误
——强对比 + 具体归因
```

## 设计原则

1. **不编造**：数字、案例、他人言论必须有来源。骨架不能用来制造不存在的事实。
2. **不靠强度词**：「震惊」「必看」「99% 的人不知道」这类词属于零信息量。
3. **承诺必须兑现**：钩子只负责让人点开，内容负责让人留下。
4. **通用即失败**：如果这句话任何同行账号都能发，它就不是你的钩子。

## License

MIT
*（内容由AI生成，仅供参考）*
