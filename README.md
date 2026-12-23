# 元极恒一作品总库 · AtomGit 容灾副本

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![AtomGit](https://img.shields.io/badge/AtomGit-zongyuangen-orange.svg)](https://atomgit.com/zongyuangen)

> Ω₀⊂⊙∞⊂Ω | DID-BR-000002

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
- 主仓（正本）：ModelScope 私有数据集 `zongyuanroot/yuanji-works`
- 本副本：AtomGit 私有仓 `zongyuangen/yuanji-works`（灾备镜像）
- 锚定：Ω₀⊂⊙∞⊂Ω ｜ DID-BR-000002 ｜ 节点 元极恒一节点锚点

## 副本口径

| 目录 | 件数 | 说明 |
|---|---|---|
| `works/creative` | 6 | 与主仓同目录同名同哈希 |
| `works/showcase` | 435 | 与主仓同目录同名同哈希 |
| **合计** | **441** | 单件最大 2.9MB；以 SHA-256 与主仓逐项对账 |

## 对账方式

```bash
# 在副本仓根目录校验 441 件哈希
sha256sum -c sha256SUMS.txt
```

- 清单：`MANIFEST.jsonl`（含 category/src/dst/sha256/bytes/ext）
- 排除项：原料打包分卷、素材台账/元数据/任务单、恢复清单、工程脚本、版本标记、测试片段，不进副本。
- 本副本为只读灾备，增量随主仓归集批次同步。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## FAQ

**What is yuanji-works?**
元极恒一作品总库 · AtomGit 容灾副本 (yuanji-works) — bash. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
