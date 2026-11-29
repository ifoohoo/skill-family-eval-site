# Skill Family Eval 公开技术文档站

本目录存放公开仓库 `ifoohoo/skill-family-eval-site` 的静态技术文档站产物（由 `skill-family-doc-render` 编译生成），集中说明 `skill-family-eval` 动态评测引擎的职责边界、四步评测流程、三层计分规则、CLI 参数与公开导出接口。浏览文档无需安装任何命令行工具。

在线访问地址：<https://ifoohoo.github.io/skill-family-eval-site/>
源码与 npm 包仓库：<https://github.com/ifoohoo/skill-family-eval>

## 安装命令行与本地浏览

安装 `skill-family-eval` 评测引擎 CLI：

```sh
npm install -g skill-family-eval
```

若只需在本地离线查看静态站点（源工作区产物位于 `docs/public/rendered/index.html`），可直接用浏览器打开 `index.html` 或启动本地只读静态服务：

```sh
python3 -m http.server 8000
```

<!-- release-skill:external-write-boundary -->
<!-- release-skill:capability:external-write-boundary -->
站点全部样式、交互脚本与搜索索引均使用带内容 SHA-256 指纹的本地相对路径，浏览时不请求外部 CDN 或远端服务。正式发布会更新 `ifoohoo/skill-family-eval-site` 的分支、标签与 GitHub Release，必须通过已批准的 `release-skill` 发布计划执行。

<!-- release-skill:safe-first-command -->
<!-- release-skill:capability:safe-first-command -->
```sh
# 安全首选命令：零写入查看引擎 CLI 帮助与就绪状态
npx skill-family-eval --help
```

## 常见故障排查

- **发布准备门禁失败（`GATE_FAILED`）**：回到源工作区依次执行 `skill-family-doc-render --check-project`、`--check-layout` 与 `--check-stale-limits`，修复覆盖锁漂移、死链、窄屏横向溢出或失效参数后重新执行 `prepare`。
- **本地预览缺少样式**：确认 `index.html` 与 `assets/theme.css`、`assets/site.js`、`assets/search-index.json`、`assets/mark.svg` 位于同一生成目录，切勿手改渲染后的 HTML 文件。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
