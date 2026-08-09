# Agent 教程站（极简版）

整个站点只有三类东西：

```
agent-guider/
├── index.html      # 站点入口（单文件，无需构建）
├── sidebar.json    # 侧边栏菜单（手动维护这一个文件）
├── .nojekyll       # 关掉 GitHub Pages 的 Jekyll，保证纯静态托管
└── content/        # 你写的教程（.md 文件）
```

没有 `vendor/`、没有生成脚本、没有 CI 配置。

## 新增一篇文章

1. 在 `content/` 下任意位置放一个 `.md`（建议用 `01-`、`02-` 前缀控制顺序）。
2. 在 `sidebar.json` 里加一条：

```json
{ "title": "我的新页面", "path": "content/xx/我的新页面.md" }
```

   - 有 `children` 的是分组（可折叠），有 `path` 的是页面。
   - 菜单标题写中文，磁盘路径建议用英文（避免中文路径编码问题）。

3. 提交并推送到 GitHub，即可看到新页面。

## 本地预览

必须在仓库根目录起静态服务器（不能直接双击 `index.html`，页面用 `fetch` 加载 json/md）：

```bash
cd agent-guider
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（如 `agent-guider`），把本目录推上去。
2. 仓库 **Settings → Pages → Build and deployment → Source** 选
   **Deploy from a branch**，Branch 选 **main**、目录选 **/ (root)**。
3. 保存后访问 `https://<用户名>.github.io/agent-guider/`。

不需要任何 workflow 文件，push 即更新。
