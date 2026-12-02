# Markdown → Open WebUI

把以 `#### User:` 和 `#### Assistant:` 标记消息的 Markdown 对话批量转换为 Open WebUI 可导入的 JSON。静态网页在浏览器内解析文件、预览结果和生成下载。

## 快速开始

打开 [GitHub Pages 站点](https://ccawmiku.github.io/md-to-openwebui/) 或本地的 [index.html](./index.html)。也可从仓库根目录启动静态服务器并访问 <http://127.0.0.1:8000/>。

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

1. 选择或拖入 UTF-8 编码的 `.md` 文件。一次最多 50 个文件，单个文件上限为 10 MiB，总上限为 50 MiB。
2. 填写模型名称，按需启用「保留思考过程」，然后转换并下载 JSON。每个文件生成一段对话，模型名称写入对话和助手消息。
3. 在 Open WebUI 的「设置 → 数据控制 → 导入聊天记录」选择 JSON，也可将文件拖入 Open WebUI 侧边栏。重复导入会创建重复对话。

## Markdown 格式

```markdown
# 对话标题

#### User:
为什么天空是蓝色的？
---
**Thoughts:**
先解释散射。
---
#### Assistant:
空气分子对短波长可见光的散射更强。
```

消息标题不区分大小写。第一条消息之前的一级标题用作对话标题，省略时取文件名。消息可以包含常规 Markdown，消息边界处的 `---` 会被清理。用户消息中的 `**Thoughts:**` 段会归入下一条助手消息，助手消息也支持用 `**Response:**` 或 `**Answer:**` 分隔思考段和答案。「保留思考过程」默认关闭，开启后会把思考段写入助手消息的 `output` reasoning 项。

## 托管与开发

从仓库根目录静态托管 `index.html`、`styles.css` 和 `app.js` 即可。项目没有服务端、运行时依赖或数据库，输入和预览保留在当前页内存中，导出文件由浏览器下载。[app.js](./app.js) 包含解析、消息树转换和表单交互。

开发及 CI 使用 Node.js 22。Playwright 会启动本地测试服务器。

```bash
npm ci
npx playwright install chromium
npm run test:all
```

## 历史版本

默认分支提供当前静态版。需要早期 Python 3.11+ / FastAPI 服务、转换 API 或 Windows EXE 打包流程时，参阅 [archive 分支的 README](https://github.com/ccawmiku/md-to-openwebui/blob/archive/README.md)。
