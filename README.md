# 我的知识库

个人技术笔记、项目文档与求职资料的沉淀地。基于 MkDocs Material 构建，推送即自动发布到 GitHub Pages。

**在线站点**：`https://lzj0814.github.io/my-knowledge-base`

## 仓库用途

- **技术笔记**：嵌入式（STM32 / FreeRTOS）、编程、电子基础
- **求职资料**：面试题库、公司调研、简历素材
- **项目文档**：毕设（YOLOv8 手势识别边缘部署）及个人项目
- **读书与课程**：学习笔记、书摘

## 目录结构

```
my-knowledge-base/
├── .github/workflows/ci.yml   # 自动部署工作流
├── docs/
│   ├── index.md               # 网站首页
│   ├── guide/                 # 使用规范（命名 / 流程）
│   │   ├── naming.md
│   │   └── workflow.md
│   ├── notes/                 # 笔记主体
│   │   ├── embedded/          # 嵌入式技术
│   │   └── career/            # 求职面试
│   ├── projects/              # 项目文档
│   ├── _templates/            # 笔记模板
│   │   └── note-template.md
│   └── assets/images/         # 图片资源
├── mkdocs.yml                 # 站点配置
├── requirements.txt           # Python 依赖
├── .gitignore
└── README.md                  # 本文件
```

## 本地预览

```bash
pip install -r requirements.txt
mkdocs serve
```

浏览器打开 `http://127.0.0.1:8000`，保存文件后自动刷新。

## 更新流程

1. 在 `docs/` 下新建或编辑 `.md`（套用 `_templates/note-template.md`）
2. `git add . && git commit -m "notes: 简短说明" && git push`
3. 等待 1–3 分钟，线上自动更新

详细规则见 `docs/guide/naming.md` 与 `docs/guide/workflow.md`。

## 注意事项

- 仓库为 **Public**（GitHub Pages 免费发布的前提），请勿放入身份证、手机号、密钥、公司保密资料等敏感信息。
- 需要私密内容时：另建一个 Private 仓库存原始笔记，本仓库只放可公开部分。
