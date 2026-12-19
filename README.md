# 狗了个狗 (Dog Match)

一个单文件 HTML 三消小游戏：36 种狗头像堆叠在草地上，点没被压住的狗放进 7 格托盘，三只同品种消除，托盘满了输，清空过关。

A single-file HTML match-3 mini game: 36 dog breeds stacked on a lawn. Tap an uncovered dog to move it into the 7-slot tray; three of the same breed clear. Fill the tray and you lose; clear the board to win.

## 玩法 / How to play

- 点一只没被压住的狗，它会跳进下方托盘
- 托盘里凑齐 3 只同品种自动消除得分
- 托盘 7 格放满还没消除就输了
- 共 13 关自动闯关，越往后品种越多、层数越厚、道具越少
- 道具：撤回、洗牌、提示

## 运行 / Run

不用安装、不用构建。浏览器直接打开 `index.html` 就能玩，手机电脑都行。

No build step. Just open `index.html` in any browser.

也可以用 GitHub Pages 部署：仓库 Settings → Pages → Branch 选 `main` / root，保存后等一分钟就有在线地址。

## 技术 / Tech

- 纯原生 HTML/CSS/JavaScript，单文件约 40KB，零依赖
- 狗头像用代码绘制（SVG/CSS 按品种配色），无外部图片资源
- 深色模式自动适配

## 许可证 / License

[MIT](LICENSE)
