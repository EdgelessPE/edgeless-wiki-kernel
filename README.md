# Edgeless Wiki (With VitePress)
本仓库是 Edgeless 官方文档的源代码仓库，目前仅接受错误修改 PR，不接受大篇幅新内容 PR。

## 本地开发

使用 Node.js 24 和 pnpm 11。使用 nvm 时，运行 `nvm use` 按 `.nvmrc` 切换 Node.js 版本。Corepack 会按 `package.json` 中的版本运行 pnpm。

```sh
corepack enable pnpm
pnpm install --frozen-lockfile
pnpm dev
```

运行 `pnpm build` 生成静态站点。
