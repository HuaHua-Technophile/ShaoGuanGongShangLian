<p align="center">
  <a href="#七个栏目哪些已有正文">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoGuanGongShangLian@main/docs/showcase/readme-overview-v3.jpg" alt="韶关市工商联前端的栏目状态示意。两项已录入、五项为预留入口；右侧是本机章程页截图。" width="960">
  </a>
</p>

<h1 align="center"><a name="韶关市工商联网站前端"></a><a name="韶关市工商联前端"></a><a name="️-韶关市工商联"></a>🏛️ 韶关市工商联</h1>

<div align="center">
  <a href="#guide-4"><img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-6252ac?style=flat-square"></a>
  <a href="#guide-3"><img alt="栏目状态" src="https://img.shields.io/badge/%E6%A0%8F%E7%9B%AE%E7%8A%B6%E6%80%81-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="章程预览" src="https://img.shields.io/badge/%E7%AB%A0%E7%A8%8B%E9%A2%84%E8%A7%88-7250bd?style=flat-square"></a>
</div>

<div align="center">

这个 Vue 3 前端用统一的导航呈现组织简介、章程和部门栏目。**七个入口中，简介与章程已录入正文，其余五个预留。** 下面可看当前章程界面，再到源码核对路由和内容的位置。

</div>

<div align="center">

[**项目介绍**](https://huahua-technophile.github.io/ShaoGuanGongShangLian/) · [查看章程图](#本机预览)<br>[栏目现状](#七个栏目哪些已有正文) · [本地运行](#本地运行) · [源码入口](#读源码)

</div>

<div align="center">

<sub>章程片段截自本机运行的前端。项目信息、完整章程与联系方式请以官方渠道为准。</sub>

</div>

<a name="七个栏目哪些已有正文"></a>

## 📋 查看栏目状态

- **[工商联简介](src/views/IntroView.vue)**。从默认的 `/intro` 读到机构简介、职能与组织概况。
- **[工商联章程](src/views/ConstitutionView.vue)**。在 `/constitution` 查看分章排版及静态正文。

<details>
<summary>展开五个预留栏目及路由</summary>

- [领导](src/views/LeadershipView.vue)　`/leadership`
- [办公室](src/views/OfficeView.vue)　`/office`
- [会员部](src/views/MemberView.vue)　`/member`
- [经济联络部](src/views/EconomicView.vue)　`/economic`
- [韶关市民营企业服务中心](src/views/ServiceView.vue)　`/service`

</details>

预留页有独立标题和空白内容区。顶部搜索尚未接入逻辑，页脚地址与备案号也是占位内容。

<a name="本机预览"></a>

<a name="guide-2"></a>

## 🖼️ 本机预览

<div align="center">

[![本机运行的章程页面局部，可见栏目名、正文标题与总则小节](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoGuanGongShangLian@main/docs/showcase/constitution-local.png)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoGuanGongShangLian@main/docs/showcase/constitution-local.png)

</div>

<div align="center">

点图可放大。本机截图取章程正文区域，适合检查文本层次、章节距离和长页阅读。

</div>

<a name="读懂栏目状态"></a>

<a name="guide-3"></a>

## 🧭 读懂栏目状态

**本地验收顺序**　从有正文的栏目验证阅读，再进入一个预留栏目确认返回路径。

1. 在首页确认简介内容能读到机构背景与职能，再从顶部导航进入章程，沿章节往下看。
2. 缩到 768 px 或更窄，打开折叠菜单。先进入一个预留栏目，再返回章程，确认两页的菜单选中状态和页脚都正常。
3. 为预留栏目准备正文时，从上方清单找到对应 Vue 文件。用现有简介或章程作排版参照，再核对将要对外发布的地址、备案号与联系方式。

<a name="本地运行"></a>

<a name="guide-4"></a>

## 🛠️ 本地运行

准备 Git、Node.js 22 和 pnpm，在终端执行。

~~~sh
git clone https://github.com/HuaHua-Technophile/ShaoGuanGongShangLian.git
cd ShaoGuanGongShangLian
pnpm install --frozen-lockfile
pnpm dev
~~~

打开终端列出的地址，按上面的顺序查看简介、章程和预留栏目。提交前可构建并预览。

~~~sh
pnpm build
pnpm preview
~~~

`pnpm build` 运行 TypeScript 检查和 Vite 构建，输出到 `dist/`。需要单独检查类型时用 `pnpm type-check`。

项目介绍页由独立的 `project-pages` 分支提供。自行部署 Vue 应用时，`/intro` 和 `/constitution` 等历史模式路由需要由宿主回退到应用的 `index.html`。放在子目录时，也要配置对应的 Vite `base`。

<a name="读源码"></a>

## 🗂️ 读源码

| 想找什么 | 文件 |
| --- | --- |
| 栏目路由、顺序和浏览器标题 | [路由表](src/router/index.ts) |
| 共用页头、页脚和当前栏目 | [App.vue](src/App.vue) |
| 手机折叠菜单与宽度判断 | [导航组件](src/components/NavBar.vue) · [视口状态](src/stores/device.ts) |
| 简介、章程与预留栏目 | [页面组件](src/views/) |

应用按路由表里的前后顺序确定切换动画，无法比较时使用淡入。Vue Router 负责导航，Pinia 记录当前视口是否为窄屏，Bootstrap 提供基础布局样式。
