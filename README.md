<p align="center">
  <a href="https://huahua-technophile.github.io/ShaoGuanGongShangLian/"><img src="docs/showcase/banner.jpg" width="960" alt="韶关市工商联网站前端的项目横幅，背景为生成的虚构滨水城市插图"></a>
</p>

# 韶关市工商联网站前端

这个 Vue 3 项目把机构简介、章程和部门栏目放进同一套网站导航。打开本地站点会先进入「工商联简介」，再从顶部切换到章程或对应的部门页面。项目介绍页展示栏目结构和源码。办事与机构信息请查官方渠道。横幅为生成插图，展示的是虚构城市。

[查看项目介绍页](https://huahua-technophile.github.io/ShaoGuanGongShangLian/) · [本地运行](#本地运行) · [读源码](#读源码)

## 七个栏目，哪些已有正文

| 栏目 | 路径 | 现状 |
| --- | --- | --- |
| [工商联简介](src/views/IntroView.vue) | `/intro` | 首页默认进入此处，包含机构简介、职能和组织概况 |
| [工商联章程](src/views/ConstitutionView.vue) | `/constitution` | 已写入静态章程正文和分章标题 |
| [领导](src/views/LeadershipView.vue) | `/leadership` | 占位页 |
| [办公室](src/views/OfficeView.vue) | `/office` | 占位页 |
| [会员部](src/views/MemberView.vue) | `/member` | 占位页 |
| [经济联络部](src/views/EconomicView.vue) | `/economic` | 占位页 |
| [韶关市民营企业服务中心](src/views/ServiceView.vue) | `/service` | 占位页 |

占位页只有标题和空白内容区。正文随前端源码保存。顶部搜索尚未接入逻辑，页脚的地址和备案号也是占位内容。

## 本机预览

<img src="docs/showcase/constitution-local.png" alt="章程页面局部，顶部依次显示栏目名、正文标题和总则小节" width="880">

这张图截自本机运行的章程页，只取正文区域，用来展示标题和段落的排版。查阅现行章程请以官方发布为准。

## 读懂栏目状态

第一次查看可以从「韶商总商会简介」开始，再进入「总商会章程」。简介可以读到背景与职能；章程的主要内容按章节和条款排版，更适合检查窄屏正文与长页阅读。顶部还列出五个预留栏目，当前源码为它们提供路由、标题和空正文，可用上表逐项核对。

如果要给预留栏目补原稿，可以从表中直达对应 Vue 文件，用现有简介和章程检查页头、正文和页脚之间的间距，再从折叠菜单回到章程。对外部署前，核对正文和占位联系方式是否已换成准备发布的内容。

## 本地运行

准备 Node.js 22 和 pnpm，在终端执行：

```sh
git clone https://github.com/HuaHua-Technophile/ShaoGuanGongShangLian.git
cd ShaoGuanGongShangLian
pnpm install --frozen-lockfile
pnpm dev
```

打开终端中列出的地址。先从首页切到「章程」，再将浏览器缩到 768 px 或更窄，打开折叠菜单，便能看到两种导航布局。也可以打开任一部门栏目，查看已预留的页面结构。

```sh
pnpm build
pnpm preview
```

`pnpm build` 运行 TypeScript 检查和 Vite 构建，输出到 `dist/`。`pnpm preview` 在本机查看构建结果。只需要检查类型时可单独执行 `pnpm type-check`。

项目介绍页由独立的 `project-pages` 分支提供。自行部署 Vue 应用时，`/intro` 和 `/constitution` 等历史模式路径需要由宿主回退到应用的 `index.html`，站点放在子目录时也要配置对应的 Vite `base`。

## 读源码

| 想看什么 | 从哪里读 |
| --- | --- |
| 添加栏目、调整顺序和浏览器标题 | [`src/router/index.ts`](src/router/index.ts) |
| 同一套页头、页脚怎样包住各栏目 | [`src/App.vue`](src/App.vue) |
| 手机上的折叠菜单与宽度判断 | [`src/components/NavBar.vue`](src/components/NavBar.vue) 与 [`src/stores/device.ts`](src/stores/device.ts) |
| 栏目正文和占位页 | [`src/views/`](src/views/) |

栏目表既定义路由，也为页面切换提供顺序。应用根据前后两个栏目的位置选择滑入方向，无法比较时使用淡入。Vue Router 负责导航，Pinia 记录当前视口是否为窄屏，Bootstrap 提供基础布局样式。
