# guloi/index

`kusilk.de5.net` 的跳板页，静态 HTML，push 到 `main` 自动部署到 GitHub Pages。

## 入口

| 项目 | 主站 | 文档 | 仓库 |
| --- | --- | --- | --- |
| LyricPatch | <https://xposed-lyricpatch.kusilk.de5.net/> | <https://docs-lyricpatch.kusilk.de5.net/> | <https://github.com/guloi/xposed-lyricPatch> |
| Jiwei 积微 | <https://jiwei.kusilk.de5.net/> | <https://docs-jiwei.kusilk.de5.net/> | <https://github.com/guloi/Jiwei> |

## 结构

- `site/`：站点文件（`index.html`、`404.html`、`assets/`、`logo.svg`、`CNAME`）
- `.github/workflows/deploy.yml`：GitHub Pages 部署

Jiwei 的主站与文档上线后无需改跳板页；链接已经按域名预留。
