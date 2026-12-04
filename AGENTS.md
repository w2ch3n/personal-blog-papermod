# ch3n.log — agent notes

这里只写“代码里看不出来、但很容易再次做错”的约定。
结构、命令、配置以 `README.md`、`hugo.yaml`、`content/`、`layouts/` 为准，不在这里重复。

## 不要再犯

- 不要换回 Stack；主题固定 PaperMod。
- 不要加回文章封面图、面包屑、评论、Profile Mode / homeInfoParams；这些是主动去掉的。
- 首页保持 Regular Mode；不要加花哨组件、动画、访问量统计。
- 文章 URL 固定 `/p/<slug>/`；改文件名或目录时必须保留 `slug`。
- 所有文章都是 page bundle：`content/post/<slug>/index.md` + `images/`。
  不要把图片放回 `static/img`，不要用 `../../img` 或 `../../../static/img`。
- 正文引用图片写 `images/xx.png`；`static/` 不是 URL 前缀。
- 旧封面图是主动删的，不要恢复；Git 历史里仍有，删除文件不会让仓库变小。
- 旅行 section 是 `/travel/`，不是 `/albums/`；示例地址不保留 alias。
- 概念页标题用词本身；保留“先用大白话讲一遍”，不要只留术语。
- 标题不做标题党；不用“一文搞懂 / 干货 / 保姆级 / 必看”。
- 正文开头不要再写 H1；标题只在 front matter。
- 事实、政策、投资类内容写最后整理日期和来源；加“以官方为准 / 不是建议”。
- 原图不进 Git；具体压图参数见 README。
- 本地先预览；未经用户确认不要 commit / push。
- Alias 只用于正式上线过的 URL 变更；示例、草稿、未上线内容不加 alias，新增前先确认。

## 语境

- 站点名 `ch3n.log`，作者 `ch3n`，不是 `wzc`。
- 定位是个人长期存档，不是教程站或资源站；读者首先是未来的自己。
