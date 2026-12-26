---
id: global-resizeobserversize
title: ResizeObserverSize 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

Web 规范定义的 [`ResizeObserverSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize) 接口。它将盒子的尺寸分别存储为行内方向和块方向的尺寸。

[`ResizeObserverEntry`](global-resizeobserverentry) 的 `borderBoxSize`、`contentBoxSize` 和 `devicePixelContentBoxSize` 属性会返回 `ResizeObserverSize` 的实例。无法直接构造这些实例。

---

# 参考

## 实例属性

### `blockSize`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize/blockSize)。

盒子在块方向上的尺寸。React Native 始终使用水平书写模式，因此该值就是盒子的高度。

### `inlineSize`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize/inlineSize)。

盒子在行内方向上的尺寸。React Native 始终使用水平书写模式，因此该值就是盒子的宽度。
