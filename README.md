# 字体字符集检测

把字体文件拖进浏览器，立刻告诉你它**属于哪个字符集**：GB2312 / GBK / Big5 / 日文 / 韩文，覆盖多少、缺哪些字。

## 功能

- 四条依据一起判：`cmap` 实测码点 + `OS/2.ulCodePageRange` + `cmap` 子表编码 + GSUB 语言标签
- 内置 10 个字符集的码点表（ASCII / Latin-1 / GB2312-80 / GBK / Big5 / Big5-HKSCS / JIS X 0208 / Shift-JIS / KS X 1001 / UHC）
- 每个字体出结论 + 覆盖条 + 缺失字数 + 示例文字，可一键复制结论
- 纯本地运算，字体不上传

## 安装

- **在线版**：<https://bttlimit.github.io/font-charset-checker/>
- **离线**：下载 `index.html` 双击打开，或 clone 仓库直接开。

## 使用

- 把 `.ttf` / `.otf` / `.ttc` / `.otc` / `.woff` 拖进框里（支持一次多个，也可以点框选文件）。
- 看结论和覆盖条；展开「示例」可以直接看这个字体渲染出来的效果。
- WOFF2 不支持（需要 brotli 解压），先转成 ttf/otf。

<details>
<summary>详细说明（原有内容）</summary>

把字体文件拖进浏览器，立刻告诉你它**属于哪个字符集**：GB2312 / GBK / Big5 / 日文 / 韩文，覆盖多少、缺哪些字。

单文件网页，纯本地运算，字体不会上传到任何地方。

**在线使用**：<https://bttlimit.github.io/font-charset-checker/>

## 为什么单独做一个

给中文字幕挑字体时，常见的坑是：字体名字写着「简繁」，实际只有 GB2312 的 6763 个字，某些生僻字直接变豆腐块；或者反过来，一个日文字体看起来什么都有，但简体中文标点全错。

系统里看「字符集」那一栏，写的是 `OS/2.ulCodePageRange` 的声明，**声明和实际字形经常不一致**。这个工具直接扫 `cmap` 里的真实码点，两边对照着看。

## 用法

1. 双击 `index.html`（或打开[在线版](https://bttlimit.github.io/font-charset-checker/)）
2. 把 `.ttf` / `.otf` / `.ttc` / `.otc` / `.woff` 拖进框里，也可以点框选文件，支持一次拖多个
3. 每个字体出一张卡片：结论、覆盖条、缺失字数、示例文字
4. 「复制结论」把结果拷走

## 判定依据

四条一起看，不是只看一个字段：

- `cmap` 实测码点覆盖（主判据）
- `OS/2.ulCodePageRange` 的声明位
- `cmap` 子表的编码类型
- GSUB 的语言系统标签

## 覆盖的字符集

| 字符集 | 字符数 |
| --- | --- |
| ASCII | 128 |
| Latin-1 | 256 |
| GB2312-80 | 6763 |
| GBK | 21886 |
| Big5 | 13053 |
| Big5-HKSCS | 20474 |
| JIS X 0208 | 6879 |
| Shift-JIS | 7070 |
| KS X 1001 | 8224 |
| UHC | 17768 |

码点表是内置的（base64 位图），不依赖浏览器的 `TextDecoder`——WHATWG 的解码表和标准字符集并不完全一致，直接用会把「编码能解」当成「字体有这个字」。

## 已知限制

- **WOFF2 不支持**：需要 brotli 解压，会提示先转成 ttf/otf。WOFF1 可以。
- TTC 会逐个 face 检测，卡片按 face 分开。
- 判定的是**码点覆盖**，能显示成什么字形（比如日文字体里的简繁写法差异）不在检测范围内。
- 变量字体只按默认实例的 `cmap` 判断。

## 许可

[MIT](LICENSE)

</details>
