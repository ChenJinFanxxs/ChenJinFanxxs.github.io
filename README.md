# 陈劲帆的个人网站

记录个人思考、阅读、财富实践、项目与成长经历的个人网站。

## 项目导航

| 仓库 | 用途 | 维护入口 |
| --- | --- | --- |
| [ChenJinFanxxs.github.io](https://github.com/ChenJinFanxxs/ChenJinFanxxs.github.io) | 个人网站的静态发布文件 | 当前仓库 |
| [chen-personal-os](https://github.com/ChenJinFanxxs/chen-personal-os) | Personal OS 私人工作台，包含理财、英语训练、Skill 收录库 | 仓库 README |
| [-](https://github.com/ChenJinFanxxs/-) | 小丑鱼个人网站，Next.js 静态导出项目 | README 与 `docs/` |
| [CCCCde](https://github.com/ChenJinFanxxs/CCCCde) | React + Vite 工具作品集，包含二维码生成组件 | 仓库 README |

## 当前仓库结构

本仓库包含 Next.js 生成的静态发布文件，根目录没有 `package.json`，不作为可直接执行 `npm run dev` 的源码工程。

- `index.html`：网站首页。
- `about/`：关于页面。
- `projects/`：项目页面。
- `thinking/`：思考记录。
- `wealth/`：财富实践。
- `reading/`：阅读与书架。
- `images/`：图片资源。
- `_next/`：构建生成的脚本与样式。
- `.nojekyll`：静态发布配置文件。

## 维护约定

内容、布局与交互应优先在对应源码工程中修改，重新构建后更新发布文件；直接修改生成的 HTML 或 `_next/` 文件，可能在下次发布时被覆盖。

仓库更名时需同时检查部署路径、工作流与外部链接。`ChenJinFanxxs.github.io` 是账号站点仓库，应保留这一命名。

## 待整理事项

- `CCCCde` 与 `-` 的名称不便辨认；更名前先检查各自部署路径和工作流。
- 个人主站的源码工程位置仍需确认，不能将静态发布文件当作完整源码。
- 《破门而入·像素战术》仍是本地项目，本清单不将其标记为已部署。
