# 韶关市工商联门户网站前端 · ShaoGuanGongShangLian

本仓库保存韶关市工商联门户网站的前端源码。页面包括机构简介、章程、领导与机构、经济服务、会员及服务栏目。项目使用 Vue 3、TypeScript 和 Vite。

## 本地开发

准备 Node.js 和 pnpm，在仓库根目录执行：

```sh
pnpm install
pnpm dev
```

开发地址以 Vite 在终端中的输出为准。

```sh
pnpm type-check
pnpm build
pnpm preview
```

`pnpm build` 执行类型检查和生产构建，`pnpm preview` 用于本地查看构建结果。

## 源码导航

- [`src/views`](src/views/) 包含各栏目页面。
- [`src/router`](src/router/) 定义页面路由。
- [`src/components`](src/components/) 保存共用组件。
