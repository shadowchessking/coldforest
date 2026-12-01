# 冷原守夜人 · 官网

单页静态站，无构建、无依赖。整个文件夹直接上传到 GitHub Pages 即可。

## 目录

```
index.html        页面主体（文字在最上面的 SITE 块里）
img/hamm.jpg      首屏立绘
img/qr.png        TapTap 跳转二维码（监测链接生成）
fonts/title-900.woff2  标题字体（只含「冷原守夜人」5 个字）
```

## 改文字

打开 `index.html`，最上面：

```js
const SITE = {
  title:     '冷原守夜人',
  subtitle:  '伪 人 夜 巡',
  intro:     '在茫茫的雪夜中……',
  statsText: '11 个结局，38 个伪人……',
  statsHtml: '<span class="n">11 个结局</span>，……',
  btnText:   '这里跳转',
  ctaText:   '在 TapTap 试玩',
  jumpUrl:   'https://tap.cn/EnZHgAeu',
  footer:    '旧日残辉工作室'
};
```

- `intro` 是简介，纯文字
- `statsHtml` 支持 HTML，用 `<span class="n">文字</span>` 包住的部分会显示成金色
- `jumpUrl` 是跳转地址，目前是 REP 监测链接，**不要随便改**，改了统计就断了

## 改图片

- 换首屏立绘：替换 `img/hamm.jpg`（建议竖图，宽 1080 以上）
- 换二维码：替换 `img/qr.png`

## 发布到 GitHub Pages

1. 新建仓库，名字 `coldforest`，选 Public
2. 进仓库 → Add file → Upload files → 把本文件夹里的 `index.html`、`img/`、`fonts/` 一起拖进去 → Commit
3. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)` → Save
4. 等 1–2 分钟，地址是 `https://<用户名>.github.io/coldforest/`

## 注意

- 跳转链接是 REP「游戏跳转」资源的监测链接，官网是它的放置位置。删了或改了，那条资源就没有转化数据。
- 字体只包含「冷原守夜人」五个字，改标题用别的字会显示成默认字体。
