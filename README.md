# 拾音 · 华语流行简谱

[打开曲库](https://shiyin-jianpu.superskunk512.chatgpt.site/) · [开始视唱练习](https://shiyin-jianpu.superskunk512.chatgpt.site/#practice)

一份适合手机、平板和电脑的单文件简谱册，收录 924 首华语歌曲的主旋律简谱和 7 组视唱练习。曲谱、钢琴采样和练习生成器都在 `index.html` 中，无需安装依赖或构建。

## 使用

- **本地打开**　下载 [index.html](https://github.com/LinYiLiang256/numbered-notation-sightsinging-chinese-pop/raw/refs/heads/main/index.html)，用支持 JavaScript 的浏览器打开。聊天软件的附件预览可能只显示静态选谱，手机上可直接使用上方网页版。
- **读谱**　按曲名、歌手或拼音搜索。点音符听钢琴单音，播放时可以变速、移调、开启节拍器或循环练习选定的小节。
- **视唱**　点「视唱」选择练习，再点「换一条」随机生成 8 小节。点「本题记号」下的讲解可定位到谱中的示例。点爱心保存这条练习。
- **分享**　点「分享」复制单曲或练习链接。链接与内置二维码指向上方网页版。自行部署到其他域名时，需同步替换 `publicBook`、`bookQR` 和静态预览区中的网址。

读谱、钢琴播放和随机出题可离线使用。歌词首次匹配需要联网，部分曲目可能缺词、版本不符或对位不准，可通过「校对歌词」导入 LRC 或 TXT。收藏、练习记录和导入的歌词保存在当前浏览器中。

## 来源与说明

- 第 001–909 首取自 [Music X Lab · POP909](https://github.com/music-x-lab/POP909-Dataset)，按主旋律轨转谱并量化节奏。[原论文](https://arxiv.org/abs/2008.07142)由 Ziyu Wang 等发表于 ISMIR 2020。原仓库的 MIT 许可文本保留在页面「曲谱来源」中。
- 第 910–924 首依据[人人钢琴网](https://www.everyonepiano.cn/)及[乐谱数据集](https://www.modelscope.cn/datasets/wayen7/music-scores-collection)的钢琴谱、吉他谱整理，部分为视唱选段。页面中可查各曲来源。转谱与原唱的节奏、调性和反复可能有差异。
- 钢琴使用 Alexander Holm 的 [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3)（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)）。从 [Tone.js 音频库](https://github.com/Tonejs/audio/tree/master/salamander)选用 26 个采样，经过裁剪、音量和音高校准后嵌入页面。
