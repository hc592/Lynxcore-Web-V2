# 凌芯智能 LynxCore 官网静态页（0609 修改版）

本压缩包为按《0609 第一版的建议》调整后的静态官网文件。

## 文件结构

```text
.
├── index.html
├── products.html
├── solutions.html
├── cases.html
├── about.html
├── contact.html
├── styles.css
├── script.js
├── robots.txt
├── sitemap.xml
└── README.md
```

## 本次调整摘要

- 统一文件名，修复原上传文件中 `index(16).html`、`styles(5).css` 等带括号命名可能导致的引用问题。
- 保留浅色灰白背景与紫色主题色，字体路径调整为 `./fonts/`。
- 减少全站 Section 留白与卡片间距。
- 首页痛点与方案对照区：移入解决方案页“四大核心痛点”内容，隐藏原 icon，放大文字并降低留白。
- 首页与关于页资质背书区：单位/机构作为第一行，活动与荣誉作为第二行浅灰说明。
- Footer 重新排版，将“核心产品与服务”“重点服务行业”改为纵向排列，并调整企业名称字号。
- 产品页：缩小图片展示比例，放大文字；物理AI算法卡片由 5 个补充为 6 个。
- 解决方案页：删除“四大核心痛点”区块；四步服务流程增加流程图式箭头表现。
- 案例页：项目背景重新排版、加大行距、右侧图片适当缩小；整体字号与留白优化。

## 本地预览

```powershell
python -m http.server 4173
```

然后访问：`http://localhost:4173/`

## 资源说明

页面仍引用图片资源目录 `resource/image/`。字体按建议引用 `fonts/` 目录：

```text
fonts/Xolonium.woff2
fonts/SourceHanSansCN_Normal.woff2
```

如果部署时图片或字体缺失，请将原项目中的 `resource/image/` 与 `fonts/` 目录一起放入本目录。
