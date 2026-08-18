# Contributing

感谢贡献！本仓库欢迎任何智能卡/支付/安全相关规范文档。

## 如何贡献

1. Fork 本仓库
2. 添加文件到对应分类目录
3. 更新 `specs/INDEX.md` 索引
4. 提交 Pull Request

## 添加 Markdown 规范

放入 `specs/<category>/`，文件名用英文，格式：`标准名_版本_主题.md`

示例：`GP_Card_Spec_v2.3.1_PublicRelease.md`

### Frontmatter 要求

每个 Markdown 文件必须包含 YAML frontmatter：

```yaml
---
title: "GlobalPlatform Card Specification v2.3.1"
standard: "GPC_SPE_034"
publisher: "GlobalPlatform"
topic: "globalplatform card-management secure-channel"
---
```

字段说明：
- `title` — 文档完整标题
- `standard` — 标准编号（无编号可用 `source: "来源描述"`）
- `publisher` — 发布机构（EMVCo / GlobalPlatform / PBOC / ISO / GM/T 等）
- `topic` — 空格分隔的主题关键词，用于搜索

### 内容格式

- 使用标准 Markdown 语法
- 表格用管道符格式
- 保留原文结构（章节编号、附录等）
- 移除页码、页眉页脚等 PDF 噪声

## 添加原始文件

原始 PDF/HTML 放入 `source/<category>/`，文件名尽量与 specs 中对应 .md 一致。

## 分类目录

| 目录 | 内容范围 |
|------|----------|
| `crypto/` | SM2/SM3/SM4/ZUC，GM/T 系列，密码相关 |
| `emv/` | EMVCo 规范（接触/非接触/3DS/Token） |
| `gp/` | GlobalPlatform（卡片/设备/TEE） |
| `javacard/` | Java Card 平台（VM/RE/API） |
| `pboc/` | PBOC IC卡规范、QPBOC、eCNY |
| `iso/` | ISO/IEC 7816, 14443 |
| `etsi/` | ETSI UICC/SIM 相关 |
| `visa/` | Visa 支付规范 |
| `mastercard/` | Mastercard 支付规范 |
| `reference/` | 论文、NFC、FIDO、MIFARE、OpenPGP、PIV、HCE |

新分类需要时可以创建新目录。

## 更新索引

修改 `specs/INDEX.md`，在对应分类表格中添加一行：

```markdown
| 文件名.md | 简要描述 |
```

## 注意事项

- 请确保你有权分享该文件（公开规范/已发布标准/允许再分发）
- 标注来源和版本号
- 一个 PR 可以包含多个文件
