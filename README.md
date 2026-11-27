# Skill Family Eval 公开技术文档站

本目录对应公开仓库 `ifoohoo/skill-family-eval-site` 的静态技术文档站产物（由 `skill-family-doc-render` 编译生成），集中提供 `skill-family-eval` 动态评测引擎的两句话职责边界、四步快速上手、三层计分规则与单向专业结论参考。浏览站点无需安装任何命令行工具。

在线访问地址：<https://ifoohoo.github.io/skill-family-eval-site/>
源码与 npm 包仓库：<https://github.com/ifoohoo/skill-family-eval>

## 安装命令行与本地浏览

安装 `skill-family-eval` 评测引擎 CLI：

```sh
npm install -g skill-family-eval
```

若仅需本地离线浏览静态文档站（源工作区为 `docs/public/rendered/index.html`），可直接打开 `index.html` 或启动本地只读服务：

```sh
python3 -m http.server 8000
```

<!-- release-skill:external-write-boundary -->
<!-- release-skill:capability:external-write-boundary -->
站点所有样式、脚本与搜索索引均采用纯离线相对路径并附带内容 SHA-256 指纹，浏览时不访问外部 CDN 或远端服务。正式发布会更新 `ifoohoo/skill-family-eval-site` 的分支、标签与 GitHub Release，均须通过经批准的 `release-skill` 发布计划执行。

<!-- release-skill:safe-first-command -->
<!-- release-skill:capability:safe-first-command -->
```sh
# 安全首选命令：在源工作区零写入查看引擎帮助与就绪状态
npx skill-family-eval --help
```

## 常见故障诊断

- **发布准备门禁失败（`GATE_FAILED`）**：回到源工作区执行 `skill-family-doc-render --check-project`、`--check-layout` 与 `--check-stale-limits`，修复覆盖锁、死链、窄屏溢出或失效选项后重新执行 `prepare`。
- **本地预览样式缺失**：确认 `index.html` 与 `assets/theme.css`、`assets/site.js`、`assets/search-index.json`、`assets/mark.svg` 位于同一生成目录内，切勿手改生成的 HTML 产物。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
