# Color Lab

单文件 Web 调色学习工具。纯 WebGL + vanilla JS，无构建步骤，浏览器直开。

![screenshot](https://via.placeholder.com/800x400?text=Color+Lab)

## 功能

- **基础参数**：曝光 / 对比 / 饱和度 / 自然饱和度 + 明暗四段（高光/阴影/白/黑）+ 色温色调 + 6 路通道偏色（阴影/高光各 RGB）+ 胶片（颗粒/褪色/暗角）
- **曲线编辑器**：简化模式 5 点参数曲线（新手友好）+ 自由模式任意点；RGB/R/G/B 四通道；背景直方图叠加；6 个摄影场景预设；状态自动解说
- **真胶片 LUT**：5 个经典胶片 LUT 内置（Portra 160、Ektar 100、Superia 200、Reala 100、Vista 200）；支持导入任意 `.cube`；支持导出当前参数为 `.cube` LUT
- **参数反推**：上传参考图，启发式分析 LAB 均值/方差 + 阴影高光均值，自动填回参数
- **对比预览**：空格键原图 / 分屏拖拽 / 参数 5 档扫描网格
- **Undo/Redo**：`Ctrl+Z` / `Ctrl+Shift+Z`，覆盖所有状态
- **变换**：旋转 90°/180°/270° + 水平/垂直翻转
- **主题切换**：Studio 暗色 / Island 动森风（右上角 🏝 切换）
- **Shader 质感优化**：线性空间运算 / 稳定 grain / 8-bit 抖动 / 明暗四段柔化 mask

## 使用

双击 `index.html` 即可。无需构建，无需 server。

## 键盘快捷键

| 按键 | 功能 |
|---|---|
| `Space` | 按住预览原图对比 |
| `Ctrl+Z` | 撤销 |
| `Ctrl+Shift+Z` / `Ctrl+Y` | 重做 |
| `R` | 重置参数 |
| `E` | 导出图片 |
| `L` | 导出当前参数为 `.cube` LUT |

## 内置 LUT 来源

`luts/*.cube` 文件来自 [YahiaAngelo/Film-Luts](https://github.com/YahiaAngelo/Film-Luts)（MIT 协议，G'MIC 胶片库生成）。见 `luts/LICENSE.txt`。

为支持 `file://` 双击打开，这些 LUT 也以 `<script type="text/cube">` 内联在 `index.html` 底部。

## 技术栈

- 纯 HTML + CSS + JS，无构建依赖
- WebGL 1.0 fragment shader 做所有像素处理
- 3D LUT 以 `N × N² × RGBA` 2D 纹理形式烘焙，shader 里三线性插值采样
- 曲线以 `256 × 4` 2D 纹理形式烘焙（4 行分别为 master / R / G / B）
- 单调三次 Hermite + Fritsch-Carlson 限制做曲线插值，保证单调

## License

MIT
