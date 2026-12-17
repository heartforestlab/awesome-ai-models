# Contributing / 贡献指南

感谢你帮助改进这份文档！Thanks for helping improve this documentation!

## 如何贡献 / How to contribute

- 补充或更新模型家族、许可条款与官方文档链接
- 新增经过核验的开源工具仓库（推理 / 训练 / 量化 / 评测 / 清单）
- 修正失效链接、Star 数、许可信息或翻译

You can:

- Add or update model families, license notes and official documentation links
- Add verified open-source tool repositories (inference / training / quantization / evaluation / lists)
- Fix broken links, star counts, license information or translations

## 收录标准 / What we accept

1. **可核实 / Verifiable** — GitHub 仓库需公开存在，且能用 GitHub API 查到；官方链接需能打开。
2. **主题相关 / On-topic** — 开源 AI 模型、许可、部署工具链、量化、评测或高质量学习资源。
3. **准确性 / Accurate** — 模型版本、参数与许可须有官方模型卡、官方公告或可靠来源支撑；不收录未经核实的传闻与跑分。
4. **合规 / Compliant** — 不提供绕过许可、绕过服务条款、盗用或非法分发模型权重的工具或方法。
5. **文档优先 / Documentation-first** — 本仓库托管文档与索引，不托管模型权重、不提供下载镜像。

## 提交格式 / Entry format

仓库条目请放在 [docs/deployment-and-quantization.md](docs/deployment-and-quantization.md) 对应分类下，并在**中英两个语言版本**同步更新：

```markdown
- **[owner/repo](https://github.com/owner/repo)** `语言` · 许可 · ⭐ 数量 — 中文简介 / Short English description.
```

模型家族条目请放在 [docs/model-landscape.md](docs/model-landscape.md)，并附官方入口链接与许可层级。

## 提交方式 / How to submit

- **小改动**（typo、链接、Star 数）：直接开 Pull Request。
- **新增模型家族或工具**：建议先开 Issue 说明来源与核验方式，或提 PR 并附官方依据。

请保持条目按 Star 数量大致降序排列，避免重复；改动涉及数据时请注明核实日期。

- **Small changes**: open a Pull Request directly.
- **New families or tools**: open an Issue first with sources and verification, or submit a PR with official references.

Keep entries roughly sorted by stars, avoid duplicates, and state the verification date when data changes.

## 行为准则 / Code of Conduct

请友善、尊重地交流。See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Be kind and respectful. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
