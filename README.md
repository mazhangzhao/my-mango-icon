# my-mango-icon

芒果短剧图标 · GitHub Pages 静态图床（jsDelivr 镜像加速）。

## 访问地址

- 预览页：https://mazhangzhao.github.io/my-mango-icon/
- WebP 直链（推荐，17KB）：https://fastly.jsdelivr.net/gh/mazhangzhao/my-mango-icon@main/mango-drama-icon.webp
- PNG 直链（兼容兜底，201KB）：https://fastly.jsdelivr.net/gh/mazhangzhao/my-mango-icon@main/mango-drama-icon.png
- 高清 WebP 1024（42KB）：https://fastly.jsdelivr.net/gh/mazhangzhao/my-mango-icon@main/mango-drama-icon-1024.webp

## 文件

| 文件 | 尺寸/体积 | 说明 |
| --- | --- | --- |
| `mango-drama-icon.webp` | 512×512 / 17KB | 网页优先加载，透明底 |
| `mango-drama-icon.png` | 512×512 / 201KB | 通用兼容兜底，透明底 |
| `mango-drama-icon-1024.webp` | 1024×1024 / 42KB | 高清网页版 |
| `index.html` | — | 图标预览页（WebP 优先、PNG 兜底） |

> 原始 1536×1536 PNG（2.5MB）已在本地备份，未入库。

## 加速镜像

jsDelivr 会按域名自动择优，可互换使用：

- `https://fastly.jsdelivr.net/gh/<owner>/<repo>@main/<file>`
- `https://gcore.jsdelivr.net/gh/<owner>/<repo>@main/<file>`
- `https://cdn.jsdelivr.net/gh/<owner>/<repo>@main/<file>`

## 更新方式

替换图片或修改页面后，在本目录执行：

```powershell
git add .
git commit -m "update icon"
git push
```

推送 `main` 分支后，GitHub Pages 约 1 分钟重新发布；jsDelivr 缓存刷新通常需几分钟，必要时可在 URL 后加版本号或查询参数规避缓存。

> 说明：本仓库通过加速镜像推送；Pages 由 GitHub 官方托管，jsDelivr 为只读镜像，直链长期有效。
