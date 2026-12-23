# 圣诞树 · 给王秀

同款「代码敲出来的浪漫」：紫色星云 + 银白粒子丝线树 + 金色挂灯 + 月牙 + 手写体 Merry Christmas + 一段中文小诗，开场粒子从星尘汇聚成树，丝线自下而上旋出。

- 在线地址：https://shijun-1990.github.io/christmas-tree/
- 交互：拖动旋转、双指/滚轮缩放、点一下树爆星光、自动缓慢旋转
- 按钮：光色（3 套配色）、换句话（3 组祝福）、雪、音乐
- 音乐：内置八音盒（《We Wish You a Merry Christmas》），无需任何外部链接

## 换成自己的音乐
打开 index.html，把 mp3 直链粘到这里即可（留空则用内置八音盒）：

```js
const MUSIC_URL='';
```

## 换成别的名字 / 文案
- 名字：搜索 `王秀`，改 `<div class="name">` 与 `<title>`
- 小诗：改 `.poem span` 六行，或改 JS 里的 `WISHES` 数组
