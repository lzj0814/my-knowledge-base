# 更新与检索流程

## 一、更新流程（每次写笔记）

1. **拉取最新**：`git pull`
2. **新建笔记**：从 `docs/_templates/note-template.md` 复制一份到对应分类目录
3. **本地预览**：`mkdocs serve`，打开 `http://127.0.0.1:8000` 检查排版
4. **提交推送**：

```bash
git add .
git commit -m "notes: 新增 STM32 I2C 笔记"
git push
```

5. **确认上线**：1–3 分钟后打开站点，刷新检查

提交信息前缀固定：`notes:`（笔记）/ `proj:`（项目）/ `docs:`（规范）/ `fix:`（修正）。

## 二、检索流程（找笔记）

按优先级依次尝试：

1. **站内搜索**：打开站点，用右上角搜索框（支持中文分词、标题高亮）
2. **GitHub 仓库搜索**：仓库页面按 `Ctrl+K`，输入关键词；加 `path:docs/notes/` 限定范围
3. **命令行全文搜索**：在仓库根目录执行 `grep -rn "关键词" docs/`
4. **标签浏览**：通过 front matter 的 `tags` 归类，同类笔记集中查看

## 三、维护节奏

| 频率 | 动作 |
|------|------|
| 每次写完 | 本地预览 → push → 确认上线 |
| 每周日 | 清理草稿、补标签、合并重复 |
| 每月末 | 归档过期笔记、检查链接失效 |
| 每季度 | 备份仓库（`git clone --mirror` 或打包下载） |

## 四、常见问题

- **线上没更新**：检查 Actions 是否跑绿；仓库 Settings → Pages 的 Source 是否为 `gh-pages` 分支
- **搜索不到中文**：确认 `requirements.txt` 含 `jieba`，`mkdocs.yml` 中 `plugins.search.lang: zh`
- **图片不显示**：图片放 `docs/assets/images/`，用相对路径如 `../assets/images/xxx.png`
