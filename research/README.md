# HZAU Research 科研组会版

基于 [HZAUBeamer](https://github.com/ZimingADR/HZAUBeamer) 构建，参考 [Gotham Beamer theme](https://gitlab.com/RomainNOEL/beamertheme-gotham) 的简洁设计，由 [@liurunze35960](https://github.com/liurunze35960) 贡献，独立实现。原模板及其使用方式保持不变。

## 使用

在本目录使用 **XeLaTeX** 编译两次：

```bash
xelatex main.tex
xelatex main.tex
```

修改 `main.tex` 中的标题、内容、图表和来源。示例曲线为虚构数据，仅用于展示版式；实际汇报请替换为真实图表与来源。建议使用矢量 PDF 图或高分辨率 PNG。

## 字体说明（开箱可编 + 推荐字体包）

为避免将大体积字体文件提交进 Git 仓库，主题采用**自动检测 + 回退**机制：

1. **直接编译（无需下载）**：若 `research/fonts/` 中没有 `.ttf` 文件，主题会自动回退到系统已安装的中文字体（如 Noto Sans/Serif SC、PingFang SC、Microsoft YaHei、Songti SC、SimSun 等），克隆后即可直接编译。
2. **推荐字体包（与预览一致）**：从本仓库 Release [research-fonts-v1](https://github.com/ZimingADR/HZAUBeamer/releases/tag/research-fonts-v1) 下载 `hzau-research-fonts.zip`（约 18.5 MB），解压至 `research/fonts/` 后重新编译，即可自动启用：
   - 封面 / 页标题 / 章节页 / 致谢页标题：`NotoSerifSC-SemiBold.ttf`（思源宋体 600 字重静态实例）
   - 正文与强调：`IBMPlexSansSC-Regular.ttf` / `IBMPlexSansSC-SemiBold.ttf`

两种字体均以 **SIL OFL 1.1** 发布，许可文件保存在 `fonts/OFL-NotoSerifSC.txt` 和 `fonts/OFL-IBMPlex.txt`。`research/fonts/*.ttf` 已加入 `.gitignore`，不会误提交。

## 版式与自定义配置

- 配色采用华农深绿与少量金色，页面左右边距 12 mm，图表和公式采用开放式排版；示例曲线同时用实线和虚线区分。
- 首页标识默认使用横式华农与信息学院联合标识（矢量 PDF 与原 SVG 保存在 `attachments/`，保留原有绿色和蓝色，无额外白底）。
- 章节分隔页使用 `\HZAUsectionpage{标题}`（建议紧跟在 `\section{...}` 之后），数据来源脚注使用 `\HZAUsource{...}`，结尾页使用 `\thankyoupage`。

在 `\usetheme{HZAUResearch}` **之前**可定义以下宏进行自定义：

```latex
\newcommand\HZAUfontdir{fonts/}                        % 字体目录（需以 / 结尾）
\newcommand\HZAUlogo{../attachments/hzau_logo.png}     % 替换其他学院/校徽 Logo；设为空 {} 则隐藏
\newcommand\HZAUlogowidth{22mm}                        % 封面 Logo 宽度（默认 67mm）
\newcommand\HZAUlatinfont{Arial}                       % 指定西文正文字体
\newcommand\HZAUcjkfont{Microsoft YaHei}               % 指定中文正文字体
\newcommand\HZAUheadingfont{SimSun}                    % 指定标题中文字体
```

## 致谢

- 原始贡献与设计：[@liurunze35960](https://github.com/liurunze35960)（PR #1）
- 设计灵感：[Gotham Beamer theme](https://gitlab.com/RomainNOEL/beamertheme-gotham)
- **AI 声明**：本主题初始设计与代码由 AI 辅助生成，人类负责提出需求、审阅与整合维护。特别鸣谢 6.1 Terra。
