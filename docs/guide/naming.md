# 分类与命名规则

规则写死，照做即可，不用每次纠结。

## 一、笔记放哪里

| 内容类型 | 目录 | 举例 |
|----------|------|------|
| 嵌入式技术 | `notes/embedded/` | STM32、FreeRTOS、I2C/SPI |
| 编程与算法 | `notes/programming/` | C 语言、数据结构 |
| 求职面试 | `notes/career/` | 嵌入式面试题、公司调研 |
| 项目文档 | `projects/` | 毕设、个人项目 |
| 读书课程 | `notes/learning/` | 书摘、网课笔记 |
| 杂项 | `notes/misc/` | 工具配置、环境搭建 |

类别不够用时再建子目录，目录名只用**小写英文 + 连字符**。

## 二、文件怎么命名

- **文件名**：小写英文 + 连字符，不用空格、不用中文，避免 URL 编码问题。
  - 技术笔记：`主题-子主题.md`，如 `stm32-i2c.md`、`freertos-task.md`
  - 面试资料：`公司-岗位.md`，如 `huawei-embedded.md`
  - 项目文档：`项目名.md`，如 `gesture-recognition.md`
  - 日记 / 周报型：`YYYY-MM-DD-主题.md`，如 `2026-12-01-秋招复盘.md`
- **文章标题**：正文用中文，写在 front matter 的 `title` 和一级标题里。
- **图片**：`assets/images/主题-序号.png`，如 `stm32-i2c-01.png`，正文用相对路径引用。

## 三、每篇笔记的固定结构

复制 `_templates/note-template.md`，保留 front matter：

```yaml
---
title: 文章标题
date: 2026-12-01
tags: [标签1, 标签2]
status: 完成
---
```

- `status` 只有三种值：`草稿` / `完成` / `归档`
- `tags` 控制在 3–5 个，用中文或英文均可，便于日后归类

正文顺序固定：**一句话总结 → 正文 → 坑与注意 → 参考链接**。

## 四、什么时候归档

- 过期技术笔记（如旧版本库）不删除，改 `status: 归档`，移入 `notes/misc/archive/`
- 每月最后一天做一次整理：清草稿、补标签、合并重复笔记
