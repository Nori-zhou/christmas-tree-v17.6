# christmas-tree-v17.6 🎄

一个单文件的圣诞树页面：纯 HTML + Canvas，无任何外部依赖、无 CDN、无图片素材，打开即用。

## 效果

- 深空夜色 + 星点闪烁 + 极光散射
- 程序化生成的松针、分层枝条、螺旋灯串、彩色挂球
- 顶端旋转的发光五角星、地面光晕与投影
- 两层视差的飘雪
- 点击画面：换一套灯光色板（暖金 / 冰蓝 / 绯红），并炸开一片光尘
- 自适应手机与桌面，跟随 devicePixelRatio 高清渲染

## 使用

直接双击 `index.html`，或部署后用网址访问。

## 部署到 GitHub Pages

1. 新建仓库（Public），名字随意，例如 `christmas-tree-v17.6`
2. 把本文件夹里的 `index.html` 上传到仓库根目录
3. 仓库 Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`，Branch 选 `main` / `root`，保存
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 自定义

改 `index.html` 里的这几个变量即可：

| 位置 | 作用 |
| --- | --- |
| `.stage .sub` 文本 | 副标题祝福语 |
| `PALETTES` 数组 | 三套灯光颜色 |
| `geo.topY / geo.baseY / geo.maxR` | 树的高度、底部位置、宽度 |
| `buildSnow()` 里的 `260` | 雪花数量上限 |

## License

MIT