# 🎄 粒子圣诞树 · Particle Christmas Tree

深色夜空下的发光粒子圣诞树：螺旋灯串 + 彩灯 + 飘雪 + 树顶星 + WebAudio 实时合成的《Jingle Bells》。

**单文件 HTML，零依赖、零外部请求**：双击就能跑，手机浏览器直接打开也能跑。

## 在线访问

- 电脑 / 手机同一个链接：`https://YOUR-NAME.github.io/christmas-tree/`
- 把 `YOUR-NAME` 换成你自己的 GitHub 用户名即可

## 手机上怎么用

1. 用 **Safari / Chrome / 夸克 / Edge** 等浏览器打开上面的链接（微信里点右上角 `···` → **在浏览器打开**）。
2. 想当 App 用：iOS Safari → 分享 → **添加到主屏幕**；Android Chrome → 菜单 → **添加到主屏幕**。之后点桌面图标就全屏播放。
3. 竖屏、横屏都适配，转屏会自动重新构图。

> 如果 `*.github.io` 在你的网络下打不开（国内部分运营商对它有干扰），
> 可以把这个仓库挂到 Cloudflare Pages / Vercel，拿到 `*.pages.dev` 之类的域名，或用自己的域名 CNAME 指过来。

## 交互

| 操作 | 效果 |
| --- | --- |
| 点一下屏幕 | 播放 / 关闭《Jingle Bells》（WebAudio 合成，不需要音频文件） |
| 单指拖动 / 鼠标拖动 | 旋转视角，松手带惯性 |
| 滚轮 | 拉近 / 拉远 |

## 自定义

打开 `index.html`，`<script>` 开头就是全部可调参数：

```js
var P = {
  treeH: 3.4,       // 树高（世界单位）
  treeR: 1.32,      // 底部半径
  strands: 11,      // 灯串条数 → 越密越亮
  perStrand: 200,   // 每条灯串的粒子数
  fillCount: 760,   // 体积填充粒子（太大就糊成一片亮雾）
  snowCount: 240,   // 雪花数量
  autoSpin: 0.17    // 自动旋转速度 rad/s
};

var COLORS = {
  leafDark: '16,96,60',
  leaf: '28,150,90',
  leafLight: '130,244,166',
  gold: '255,208,104',
  red: '255,74,74',
  blue: '110,186,255',
  white: '240,248,255',
  pink: '255,132,192',
  violet: '188,142,255'
};
```

换音乐：把 `toggleMusic()` 里的振荡器合成替换成 `<audio>` 即可（音乐文件放同目录）：

```js
var bgm = new Audio('song.mp3');
bgm.loop = true;
// 开：bgm.play();    关：bgm.pause();
```

## 本地运行

直接双击 `index.html` 就能看。

想在手机上预览，又不发布到外网：

```bash
# 电脑上（任意静态服务器都行）
python -m http.server 8080
```

手机与电脑连同一个 WiFi，访问 `http://<电脑内网IP>:8080`。

## 部署到 GitHub Pages

**手动**：仓库 `Settings` → `Pages` → Source 选 `Deploy from a branch` → Branch 选 `main`、目录选 `/ (root)` → `Save`。
等一分钟左右，`https://YOUR-NAME.github.io/christmas-tree/` 生效。

**脚本**：仓库根目录的 `publish-github.ps1` 会自动完成「建仓 → 上传文件 → 开启 Pages → 输出网址」：

```powershell
gh auth login                       # 先登录一次
.\publish-github.ps1 -RepoName christmas-tree
```

## 实现说明

- 纯 Canvas 2D 自己算透视投影（相机距离 / 俯仰角 / 焦距），没有 Three.js，也不加载任何 CDN。
- 光点是预渲染的 sprite 贴图，每帧约 3000 次 `drawImage`，按 devicePixelRatio 自适应（上限 2x）。
- 加色混合（`globalCompositeOperation = 'lighter'`）+ 深度衰减，做出体积感和灯光叠加效果。
