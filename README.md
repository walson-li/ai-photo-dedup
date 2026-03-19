# 🖼️ AI 智能清理重复照片 (AI Photo Deduplicator)

> 利用感知哈希 + 深度学习特征向量，智能识别并清理重复/相似照片，释放存储空间。

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## ✨ 功能特性

- 🔍 **多算法检测**：结合 pHash、dHash、aHash 三种感知哈希算法
- 🤖 **AI 特征提取**：使用 MobileNetV2 提取深度特征，识别语义相似图片
- 📊 **可视化报告**：生成 HTML 报告，直观展示重复组
- 🗑️ **安全删除**：支持预览模式（dry-run），删除前确认，移入回收站
- ⚡ **高性能**：多线程并行处理，支持百万级照片库
- 🎯 **精准阈值**：可自定义相似度阈值（0-100）

---

## 🚀 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

### 基本用法

```bash
# 扫描目录，预览重复照片（不删除）
python dedup.py --dir ~/Pictures --dry-run

# 扫描并自动移除重复项（保留最高质量版本）
python dedup.py --dir ~/Pictures --auto-clean

# 指定相似度阈值（默认 90）
python dedup.py --dir ~/Pictures --threshold 85

# 生成 HTML 可视化报告
python dedup.py --dir ~/Pictures --report report.html
```

### 命令行参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--dir` | 扫描目录路径 | 必填 |
| `--threshold` | 相似度阈值 (0-100) | 90 |
| `--dry-run` | 预览模式，不实际删除 | False |
| `--auto-clean` | 自动清理，保留最佳版本 | False |
| `--report` | 输出 HTML 报告路径 | None |
| `--recursive` | 递归扫描子目录 | True |
| `--use-ai` | 启用 AI 深度特征模式 | False |

---

## 🏗️ 项目结构

```
ai-photo-dedup/
├── dedup.py              # 主程序入口
├── core/
│   ├── hasher.py         # 感知哈希算法
│   ├── ai_features.py    # AI 特征提取
│   ├── comparator.py     # 相似度比较引擎
│   └── cleaner.py        # 安全删除模块
├── utils/
│   ├── reporter.py       # HTML 报告生成
│   └── image_utils.py    # 图片工具函数
├── tests/
│   └── test_dedup.py     # 单元测试
├── requirements.txt
└── README.md
```

---

## 🧠 算法原理

### 感知哈希（Perceptual Hash）
将图片缩放为 8×8 灰度图，计算 DCT 变换后的哈希值。汉明距离 ≤ 10 视为重复。

### AI 深度特征
使用预训练 MobileNetV2 提取 1280 维特征向量，余弦相似度 ≥ 0.95 视为语义相似。

### 质量评分
保留版本优先级：分辨率 > 文件大小 > 修改时间（越新越好）。

---

## 📈 性能基准

| 照片数量 | 感知哈希模式 | AI 模式 |
|---------|------------|---------|
| 1,000   | < 1s       | ~5s     |
| 10,000  | ~3s        | ~45s    |
| 100,000 | ~25s       | ~8min   |

---

## 🤝 贡献指南

欢迎提交 PR！请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 许可证

MIT License © 2026 walson-li
