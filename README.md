# 圣辉大教堂 · Sainte Lumière

[进入圣堂](https://hikaliliaoli.github.io/sainte-lumiere/)　·　[4K 贴图版](https://hikaliliaoli.github.io/sainte-lumiere/?quality=4k)

[![彩窗下的圣辉大教堂中殿](./preview.jpg)](https://hikaliliaoli.github.io/sainte-lumiere/)

在彩色天光里走过中殿和侧廊，沿圣阶走近管风琴，或从西门出去看看广场上的双塔。可以自由改变日照角度，观察光束、投影和尘埃一起变化。

## 操作

| 按键 | 功能 |
| --- | --- |
| WASD、Shift | 行走、快走 |
| 鼠标或方向键、滚轮 | 环顾、调整视野 |
| 1、2、3、4 | 中殿、侧廊、祭坛、广场 |
| E | 在西门前进出 |
| G | 打开实时渲染面板，调节日光、彩窗、体积雾与悬浮尘埃 |
| P、F、I | 保存当前画面、全屏、帧率 |
| Esc 或 M | 暂停和设置 |

触屏设备左侧滑动行走，右侧滑动转向。若聊天应用内置浏览器没有开启 WebGL 2，可在系统浏览器中打开链接。首页“分享”可以复制当前版本的地址。

## 加载与部署

- 网页使用 WebGL 2 和硬件加速，默认载入 2K 贴图。桌面设备可切换到 4K。首次载入后，启用近景细节的画质档会在后台继续下载雕饰。
- 所有模型、着色器与贴图均从本站加载。渲染设置保存在浏览器本地。面板支持 JSON 导入与导出，[尘埃预设](./dust.json) 可单独恢复尘埃参数。
- GitHub Pages 从 main 分支根目录发布，入口为 index.html。开发预览可在仓库根目录执行 `python -m http.server 8080 --bind 127.0.0.1`，再访问 [本地预览](http://127.0.0.1:8080/)。

## 场景与素材

教堂在 Blender 中建模，浏览器端使用 WebGL 2 渲染，包含彩窗透光、深度雾、体积光步进、平面反射与近景细节分级。彩窗采用无人物的花叶和几何纹饰，画釉图集由图像生成工具辅助制作。

表面材质来自 [Poly Haven](https://polyhaven.com/license) 的 CC0 资源，由原始贴图转换为 WebP，并将法线与粗糙度合并存储。

- [White Sandstone Blocks 02](https://polyhaven.com/a/white_sandstone_blocks_02) · [Grey Plaster 03](https://polyhaven.com/a/grey_plaster_03)
- [Fine Grained Wood](https://polyhaven.com/a/fine_grained_wood) · [Marble 01](https://polyhaven.com/a/marble_01)
- [Rusty Metal 02](https://polyhaven.com/a/rusty_metal_02) · [Quatrefoil Jacquard Fabric](https://polyhaven.com/a/quatrefoil_jacquard_fabric)

