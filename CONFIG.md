# 配置说明 · `bubble.json`

导出包里那份 `bubble.json` 的唯一职责：**把界面上每一个滑条/按钮，原样变成别人能读的数**。
下面逐字段写清楚「是什么、取什么值、用在哪」。

单位约定：
- 颜色一律 `#rrggbb`，透明度单独一个 `*A` 字段（`0~1`）；
- 长度一律 CSS 像素（`px`），除非字段名里明写 `%`；
- 角度是 `deg`。

---

## 目录

- [顶层结构](#顶层结构)
- [`style` — 外观](#style--外观)
- [`shapes[]` — 形状色块](#shapes--形状色块)
- [`items[]` — 素材](#items--素材)
- [`outline` — 自定义轮廓](#outline--自定义轮廓)
- [三层结构：为什么要有 b-fill / b-clip / b-deco / b-float](#三层结构为什么要有-b-fill--b-clip--b-deco--b-float)
- [三套常用配方](#三套常用配方)
- [排错清单](#排错清单)

---

## 顶层结构

```jsonc
{
  "app": "bubble-tuner",          // 产物标识
  "version": "v801",              // 生成它的工具版本
  "exportAt": "2026-12-07T15:23:00.000Z",
  "ref": { "w": 320, "h": 52 },   // ★ 设计基准：所有「固定像素」都是按这个宽高换算的
  "box": {                        // ★ 盒模型：内边距 / 三档最小高度 / 字号行高
    "pad": "13px 17px",           //   ← 少了这三个值，复刻出来的气泡一定比台上扁
    "minH": [52, 76, 100],        //     1 行 / 2 行 / 3 行 对应的最小高度
    "fs": 13.5, "lh": 21.6
  },
  "style": { … },                 // 外观
  "shapes": [ … ],                // 形状色块
  "items": [ … ],                 // 素材
  "outline": { … },               // 自定义轮廓
  "text": "在的，我在呀。"          // 示例文字（只是参考，换成你自己的）
}
```

`ref` 很重要：`wpx`、`axpx`、`aypx` 全部是「在这个宽度下量出来的像素」。
你的气泡如果天生比 `ref.w` 宽或窄，观感会等比变化——这是预期行为（和真机一致）。

---

## `box` — 盒模型（最容易漏、也最容易「扁一截」）

| 字段 | 类型 | 含义 |
|---|---|---|
| `pad` | CSS padding | 气泡内边距，如 `"13px 17px"` |
| `minH` | `[px, px, px]` | 1 / 2 / 3 行分别的最小高度。**v815 起通常是 `[0, 0, 0]`**（不撑高） |
| `fs` | px | 字号（只作参考，用户通常会沿用自己页面的字号） |
| `lh` | px | 行高（算行数、算高度都要它） |

**气泡多高，就是 `padding × 2 + 行数 × 行高`**（再和 `minH` 取大）。
v815 起台上预览也换成了这个口径 —— 预览里没有 `min-height` 桩，所以「气泡」页里看到多高，
搬进你的页面就是多高，不会再出现「台上两行、落地多一行空白」这种事。

想更扁一点 / 更方一点？上「气泡」页顶部的两个滑条：

| 滑条 | 作用 | 落到 CSS |
|---|---|---|
| **气泡宽度** | 预览气泡的宽（手机上气泡能到的最大宽，默认 274px） | `.bubble{max-width:…}` |
| **气泡最矮高度** | 字少时的下限（0 = 跟着文字走，不撑） | `.bubble{min-height:…}` |

点顶部 `1行 / 2行 / 3行` 会把「最矮高度」换回 52 / 76 / 100 的预设，滑条再拖就是自定值。

**只有想按行数分档撑高时**，才需要自己读 `minH`（默认 `[0,0,0]`，等于不撑）：

```js
function linesOf(el){                    // 数行盒，比 scrollHeight 准
  const tn = [...el.childNodes].find(n =>
    (n.nodeType === 3 && n.textContent.trim()) ||
    (n.nodeType === 1 && !/^qb-/.test(n.className || "")));
  const rg = document.createRange();
  rg.selectNodeContents(tn || el);
  let n = 0, last = -1e9;
  for (const q of rg.getClientRects()){
    if (!q.width && !q.height) continue;
    if (Math.abs(q.top - last) > 3){ n++; last = q.top; }
  }
  return Math.max(1, Math.min(3, n));
}
el.style.minHeight = box.minH[linesOf(el) - 1] + "px";
```

> ★ 别用 `scrollHeight / lineHeight` 数行：`min-height` 一旦把元素撑高，它也跟着变大，
> 会把 3 行判成 2 行（实测过）。

---

## `style` — 外观

| 字段 | 类型 | 含义 | 典型值 |
|---|---|---|---|
| `bg` | `#rrggbb` | 气泡底色 | `#ffffff` |
| `bgA` | `0~1` | 底色不透明度 | `0.86` |
| `allA` | `0~1` | 整个气泡（含文字/素材）的不透明度 | `1` |
| `r` | px | 圆角 | `22` |
| `bw` | px | 边框宽度（0 = 无边框） | `1` |
| `lineCol` | `#rrggbb` | 边框颜色 | `#ffffff` |
| `lineA` | `0~1` | 边框不透明度 | `0.20` |
| `eb` | px | **边缘雾化**：整个壳向外扩这么多再模糊（柔边） | `0` ~ `10` |
| `backBlur` | px | **背景模糊**：壳后面的内容被模糊多少（毛玻璃） | `0` ~ `20` |
| `inCol` | `#rrggbb` | 内阴影颜色 | `#ffffff` |
| `inA` | `0~1` | 内阴影不透明度 | `0.70` |
| `inX` / `inY` | px | 内阴影偏移 | `0` / `2` |
| `inB` | px | 内阴影模糊半径 | `6` |
| `inS` | px | 内阴影扩散 | `0` |
| `hi` | bool | 上缘 1px 高光（`inset 0 1px 0 rgba(255,255,255,.62)`） | `true` |
| `shCol` | `#rrggbb` | 外阴影颜色 | `#000000` |
| `shA` | `0~1` | 外阴影不透明度 | `0.30` |
| `shX` / `shY` | px | 外阴影偏移 | `0` / `8` |
| `shB` | px | 外阴影模糊半径 | `26` |
| `shS` | px | 外阴影扩散（负数=收紧） | `0` |
| `fg` | `#rrggbb` | 文字颜色 | `#35413a` |
| `fgA` | `0~1` | 文字不透明度 | `1` |
| `imOver` | bool | 素材层盖在文字**上方**（默认在下方） | `false` |
| `mirror` | bool | 镜面：翻「形状/素材」层，**不翻壳**（壳带 blur，翻了会出毛边），见 [`mirror`](#mirror--镜面左右翻) | `false` |
| `stageBg` | `#rrggbb` | *仅供预览*：调参器的预览底色 | `#fbf6f8` |
| `dots` | `"dot"｜"grid"｜"off"` | *仅供预览*：底纹 | `"dot"` |

> `eb` 与 `backBlur` 的区别：
> `eb`（边缘雾化）是**自己糊自己的边**，壳会比气泡大一圈；
> `backBlur`（背景模糊）是**透过壳看外面**，是毛玻璃。
> 安卓 WebView 上 `backBlur` 很贵（每帧回采像素），能不用就不用。

---

## `shapes[]` — 形状色块

画在气泡里的装饰块（一条粉带、一个圆、一个三角），**不裁剪**，可以露到气泡外面。

| 字段 | 类型 | 含义 |
|---|---|---|
| `kind` | `"rect"｜"circle"｜"triangle"` | 形状 |
| `w` / `h` | `%` | 宽/高，**相对气泡宽 / 气泡高** |
| `rad` | `%` | 圆润度（`rect` 的四角、`triangle` 的三个角）；`rect` 拉到 50 就是胶囊 |
| `wpx` / `hpx` | px | 同上换算成固定像素（想让它不随气泡伸缩时用） |
| `color` | `#rrggbb` | 颜色 |
| `alpha` | `0~1` | 不透明度 |
| `x` / `y` | `%` | 中心位置（气泡左上角为 0,0），允许 `-50~150` 让它探出气泡 |
| `rot` | deg | 旋转 |
| `blur` | px | 雾化（`0~10`） |

> 三角形不是 `border` 画的，是按真实像素算切线的圆角三角（SVG），所以拉伸不会变尖。

---

## `items[]` — 素材

| 字段 | 类型 | 含义 | 建议 |
|---|---|---|---|
| `file` | string | 图片路径，如 `assets/asset-01.png` | **必须和包内文件名逐字一致** |
| `x` / `y` | `%` | 中心位置（相对气泡宽高） | 老字段；新代码用下面两组 |
| `size` | `%` | 宽（相对气泡宽） | 老字段，会随气泡变宽放大 |
| `wpx` | px | **固定像素宽** | ★ 推荐 |
| `refW` / `refH` | px | `wpx`/`axpx` 是按这个设计基准算的 | 用 height 做重映射时也需要 |
| `abx` | `"l"｜"r"` | 锚哪条边（左/右） | ★ 推荐 |
| `aby` | `"t"｜"b"` | 锚哪条边（上/下） | ★ 推荐 |
| `axpx` | px | 距 `abx` 那条边的水平距离（中心点） | ★ 推荐 |
| `aypx` | px | 距 `aby` 那条边的垂直距离（中心点） | ★ 推荐 |
| `rot` | deg | 旋转 | |
| `alpha` | `0~1` | 不透明度 | |
| `blur` | px | 模糊 | |
| `blend` | bool | 正片叠底（`mix-blend-mode: multiply`），需单独一层并 `overflow:hidden` | |
| `over` | bool | 是否要盖在文字上方（实际生效看 `style.imOver`） | |
| `bri` | `-100~100` | 明暗，`brightness((100+bri)%)` | |
| `sat` | `0~200` | 饱和，`saturate(sat%)` | `100` = 原样 |
| `hue` | `-180~180` | 色调，`hue-rotate(hue deg)` | |
| `src` | string | *仅在素材没能打包时出现*：原始地址 | 自己下载到 `assets/` |

**如果你页面里的气泡宽度和 `ref.w` 不一样**（多半不一样），`wpx` 与 `axpx/aypx` 要按比例缩，
否则同一张 28.8px 的贴纸在窄气泡里会显得「自己变大了」：

```js
const k = bubble.clientWidth / item.refW;   // 逐条气泡算
img.style.width = (item.wpx * k) + "px";
img.style.right = (item.axpx * k) + "px";   // 左锚写 left
```

定位写法（与调参器/真机同构）：

```html
<!-- 贴右上角，宽 28.8px，旋转 -18° -->
<img src="assets/asset-01.png"
     style="position:absolute;right:19.2px;top:4.2px;width:28.8px;
            transform:translate(50%,-50%) rotate(-18deg);opacity:1">
```

- 右锚 → `translate(+50%, …)`；下锚 → `translate(…, +50%)`；其余 `-50%,-50%`。
- 有 `bri/sat/hue/blur` 时，合成一条 `filter`：
  `brightness(…%) saturate(…%) hue-rotate(…deg) blur(…px)`（`blur` 放最后）。

### 谁压谁（`items[]` 的顺序就是叠放顺序）

数组里**靠后的画在上面**。调参器里的「移上一层 / 移下一层」改的就是这个顺序。

正片叠底的素材单独住一层（`.b-mul`，因为它要跟气泡底色相乘 + 裁进气泡），所以跨这层有两种排法：

| 想要的效果 | 怎么排 |
|---|---|
| 叠底素材**压在普通素材上面**（默认） | `.b-mul` 写在 `.b-float` **后面** |
| 叠底素材**垫在最下面**（比如先铺一层波点纹理） | `.b-mul` 写在 `.b-float` **前面** |

判据很简单：**所有 `blend:true` 的素材都排在所有普通素材之前 ⇒ 整层沉到下面**，否则压在上面。

> ★ 这两层**都不要给 `z-index`**：给了 `.b-mul` 就自成独立组，正片叠底只跟「空气」混，效果直接消失（实测）。
> 顺序靠 DOM 先后表达就够了。

---

## `outline` — 自定义轮廓

```jsonc
{
  "on": true,
  "pts": [[0.9015, 0.0295], …],   // 96 个归一化点，0~1，沿轮廓顺时针
  "refH": 52                       // ★ 捏这个形状时，预览气泡的高度（px）
}
```

用法两处：

1. **裁剪**：`clip-path: polygon(x% y%, …)`（`pts` × 100）；
2. **画底/边/内阴影**：一张 `<svg viewBox="0 0 100 100" preserveAspectRatio="none"><polygon points="…"/></svg>`。

> ★★ SVG 的 `<polygon points>` **只认纯数字，不认 `%`**。两处语法不能互相抄：
> `clip-path` 要 `%`，`points` 要去掉 `%`。

**换行数会拉伸轮廓**，用 `refH` 修（见 README 的 `remapY`）。`refH = 0` 表示旧记录，按不变形处理。

---

## `mirror` — 镜面（左右翻）

| 字段 | 在哪 | 含义 |
|---|---|---|
| `mirror` | 顶层 + `style.mirror` | `1` / `true` = 整颗气泡左右镜像 |
| `mirrorMode` | 顶层 | 固定 `"layer-transform"`，告诉你实现方式是**翻层**不是改坐标 |

**核心：坐标一律是「未镜像」的原值。** `items[].x / axpx / abx`、`shapes[].x` 都保持它在
调参器里被摆的那个位置，不要自己先翻一遍 —— 翻了就翻两次，回到原位。

```css
/* 正确：翻装饰层，不翻壳，不翻文字 */
.bubble .b-svg, .bubble .b-clip,
.bubble .b-deco, .bubble .b-float, .bubble .b-mul{ transform: scaleX(-1); }

/* 自定义轮廓（outline.on = true）时，壳也要翻 —— 轮廓本身不对称 */
.bubble .b-fill{ transform: scaleX(-1); }
```

| 层 | 翻不翻 | 为什么 |
|---|---|---|
| `.b-svg` / `.b-clip` | 翻 | 轮廓、形状裁剪 |
| `.b-deco` | 翻 | 形状色块层（**素材也可能在这**） |
| `.b-float` / `.b-mul` | 翻 | 素材层 / 正片叠底素材层 |
| `.b-fill` | **只在有自定义轮廓时翻** | 它带 `filter:blur()` 与 `box-shadow`，加 `transform` 会被提升成独立合成层、重新采样，**边缘多 1~2px 毛边**（看起来像"右边凸出来一点"）。壳左右对称，翻它没有收益 |
| `.b-text` / `.bubble` 本身 | **不翻** | 翻了字就是反的 |

**不能整层翻的时候**（比如你要逐元素算位置、或用 canvas 画）：

```js
// 素材 / 形状
x2 = 100 - x;                    // 百分比坐标
if (abx === "l") abx = "r";      // 左锚 ↔ 右锚
else if (abx === "r") abx = "l";
// axpx / aypx 不变（距最近边的距离，镜像后距离还是那个距离）
rot2 = -rot;                     // 旋转方向也要反过来
```

> 文字层绝对不要参与镜像 —— 那是"照镜子里的字"，没人想读。

---

## 三层结构：为什么要有 `b-fill` / `b-clip` / `b-deco` / `b-float`

```
.bubble
├─ .b-fill   inset 可以是负的（边缘雾化）  ← 底色 / 边框 / 内外阴影 / 背景模糊
├─ .b-svg    仅自定义轮廓                  ← 底/边/内阴影画在 SVG 上
├─ .b-clip   overflow:hidden               ← 按圆角裁（正片叠底的素材走这里）
├─ .b-deco   不裁剪                        ← 形状色块，可以露到气泡外
├─ .b-float  不裁剪                        ← 素材层，可以露到气泡外
└─ .b-text   z-index:3                     ← 文字
```

**为什么不能合成一层**：
- 边缘雾化要求壳比气泡大一圈（`inset:-eb`）并模糊，但文字/素材不能被糊；
- 形状和贴纸要能露到气泡外，可文字必须被圆角/轮廓裁住；
- 正片叠底要「只和气泡底色相乘」，所以它必须被裁在气泡里。

所以底色、裁剪、装饰、素材、文字是**五个独立的层**，各自管自己的事。
`z-index` 顺序固定：壳(-2) → 形状(-1) → 文字(3) → 盖住文字的素材(4)。

> 用负 z-index 的层，父元素必须 `isolation: isolate`（不然会被排到父元素背后去）。

---

## 三套常用配方

### 1. 奶粉果冻（软、厚、糯）

```jsonc
"style": {
  "bg": "#fff5f8", "bgA": 0.66, "r": 22, "bw": 1,
  "lineCol": "#ffffff", "lineA": 0.55, "eb": 2.5, "backBlur": 0,
  "inCol": "#ffffff", "inA": 0.75, "inX": 0, "inY": 1, "inB": 1, "inS": 0, "hi": false,
  "shCol": "#786c74", "shA": 0.35, "shX": 0, "shY": 14, "shB": 30, "shS": -14,
  "fg": "#35413a"
}
```
要点：低 `bw` + 高 `lineA`（细白边）、`eb` 给柔边、`inB=1` 给内缘亮光、阴影大而淡且负扩散。

### 2. 极简白（干净、像 iOS）

```jsonc
"style": {
  "bg": "#ffffff", "bgA": 0.92, "r": 18, "bw": 0,
  "eb": 0, "backBlur": 0,
  "inCol": "#ffffff", "inA": 0, "hi": false,
  "shCol": "#000000", "shA": 0.06, "shX": 0, "shY": 2, "shB": 6, "shS": 0,
  "fg": "#1a1a1a"
}
```

### 3. 深色玻璃（**别用 backdrop-filter**，用不透明底 + 高光）

```jsonc
"style": {
  "bg": "#22262b", "bgA": 0.94, "r": 20, "bw": 1,
  "lineCol": "#ffffff", "lineA": 0.10, "eb": 0,
  "inCol": "#ffffff", "inA": 0.08, "inX": 0, "inY": 1, "inB": 0, "inS": 0, "hi": true,
  "shCol": "#000000", "shA": 0.35, "shX": 0, "shY": 6, "shB": 18,
  "fg": "#f2f4f6"
}
```
`hi: true` 的 `inset 0 1px 0 rgba(255,255,255,.62)` 就是那条「上缘高光」，成本几乎为零，
但观感比真毛玻璃差不了多少 —— 这就是安卓 WebView 上的正确解法。

---

## 排错清单

| 现象 | 大概率原因 |
|---|---|
| 贴纸一会长一会小 | 用了 `size%`，换成 `wpx` |
| 换几行文字，贴纸飘走了 | 用了 `x/y%`，换成 `axpx/aypx + abx/aby` |
| 贴纸偏了半个宽 | `right/bottom` 定位时 `translate` 没反向 |
| 形状整块不显示 | SVG `points` 里带了 `%`（只认数字） |
| 形状边缘是折线 | 点数太少（工具导出 96 点，平滑后 480 点；自己画要多点） |
| 外阴影没了 | 用了 `clip-path`，`box-shadow` 被一起裁掉 → 换 `filter: drop-shadow` |
| 气泡变高，耳朵变长条 | 没做 `outline.refH` 的三段重映射 |
| 眯眼看有第二层气泡 | 主题自己的 `::before/::after` 或 `backdrop-filter` 还在，一起关掉 |
| 素材显示不出来 | `file` 路径与 `assets/` 文件名不一致（大小写也算） |
