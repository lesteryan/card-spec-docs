# Smart Card Specification Knowledge Base

智能卡规范知识库，覆盖 GlobalPlatform、EMV、Java Card、PBOC、ISO 7816/14443、国密（SM2/SM3/SM4）等主要标准体系。

219 篇结构化 Markdown + 500+ 原始 PDF/HTML，持续收集中。

## 内容目录

| 分类 | 路径 | 内容 |
|------|------|------|
| 国密算法 | `specs/crypto/` | SM2/SM3/SM4/ZUC，GM/T 系列（22份） |
| EMV | `specs/emv/` | EMV 4.1–4.4，非接触，3DS，Token（37份） |
| GlobalPlatform | `specs/gp/` | GP Card Spec v2.1–v2.3.1，SCP，TEE（若干） |
| Java Card | `specs/javacard/` | JC 2.1.1–3.2 VM/RE/API（多版本） |
| PBOC | `specs/pboc/` | PBOC IC卡规范 Part 1-17，QPBOC，eCNY |
| ISO | `specs/iso/` | ISO/IEC 7816，14443 |
| ETSI | `specs/etsi/` | UICC |
| Visa | `specs/visa/` | Visa 支付规范 |
| Mastercard | `specs/mastercard/` | Mastercard 支付规范 |
| 参考资料 | `specs/reference/` | NFC、FIDO、MIFARE、OpenPGP、PIV、HCE、论文 |

完整索引见 [`specs/INDEX.md`](specs/INDEX.md)。

## 文件结构

```
card-spec-docs/
├── specs/          # 结构化 Markdown（AI 可读，带 YAML frontmatter）
│   ├── crypto/
│   ├── emv/
│   ├── gp/
│   ├── javacard/
│   ├── pboc/
│   ├── iso/
│   ├── etsi/
│   ├── visa/
│   ├── mastercard/
│   ├── reference/
│   └── INDEX.md    # 全库索引
└── source/         # 原始文件（PDF/HTML）
    └── (同 specs/ 分类结构)
```

每份 Markdown 文件头部有 YAML frontmatter：

```yaml
---
title: "文档标题"
standard: "标准编号"
publisher: "发布机构"
topic: "主题关键词"
---
```

## 查找规范

```bash
# 按文件名关键词
find specs -name "*SM2*"

# 按主题
grep -rl "topic.*EMV" specs/

# PBOC 各部分
ls specs/pboc/

# GP 版本
ls specs/gp/
```

## 贡献

欢迎补充新规范文档，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

文档内容（`specs/`）以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 发布。
原始文件（`source/`）版权归原发布机构所有，本仓库仅作研究/学习用途存档。
