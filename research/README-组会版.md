# HZAU Research 组会版 v7

基于 [HZAUBeamer](https://github.com/ZimingADR/HZAUBeamer) 修改，参考 [Gotham Beamer theme](https://gitlab.com/RomainNOEL/beamertheme-gotham) 的简洁设计，独立实现。

## 使用

在本目录使用 XeLaTeX 编译两次：`xelatex main.tex`。保留 `fonts/` 和 `attachments/`，无需另外安装默认字体。修改 `main.tex` 中的标题、内容、图表和来源。示例曲线为虚构数据，仅用于展示版式。建议使用矢量 PDF 图，或清晰度足够的 PNG。

## 字体与版式

- 页面标题和封面标题使用随包附带的思源宋体 Noto Serif SC SemiBold，正文使用 IBM Plex Sans SC，数学使用 TeX 数学字体。标题采用深绿色和细线，正文用绿色标识结构，金色用于少量强调和图表对比；示例曲线还用实线和虚线区分。
- 页面左右边距为 12 mm，图表和公式使用开放式排版。长标题可以换行，但会减少正文可用高度，应按内容量调整。
- 首页标识来自提供的最终版横式 SVG，原文件和转换后的矢量 PDF 均保存在 `attachments/`，保留原有绿色和蓝色，无额外白底。
- 两种字体均以 SIL OFL 1.1 发布，许可分别保存在 `fonts/OFL-NotoSerifSC.txt` 和 `fonts/OFL-IBMPlex.txt`。Noto Serif SC SemiBold 是由原可变字体生成的 600 字重静态实例。
- 重要内容保持足够字号；科研图的标签过小时，优先在原图软件中放大坐标与图例。脚注不应承担关键信息。

可在 `\usetheme` 之前配置正文字体：`\newcommand\HZAUlatinfont{Arial}` 或 `\newcommand\HZAUcjkfont{Microsoft YaHei}`；标题仍使用随包字体。颜色和布局集中在主题样式文件中。章节页使用 `\HZAUsectionpage{标题}`。
