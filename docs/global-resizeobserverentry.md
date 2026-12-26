---
id: global-resizeobserverentry
title: ResizeObserverEntry 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

Web 规范定义的 [`ResizeObserverEntry`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry) 接口。它描述受观察元素尺寸发生变化后的新尺寸。

`ResizeObserverEntry` 的实例通过 [`ResizeObserver`](global-resizeobserver) 回调的 `entries` 参数传入。无法直接构造这些实例。

---

# 参考

## 实例属性

### `borderBoxSize`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/borderBoxSize)。

由 [`ResizeObserverSize`](global-resizeobserversize) 对象组成的数组，包含受观察元素新的边框盒尺寸。在 React Native 中，此数组始终只包含一个值。

### `contentBoxSize`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentBoxSize)。

由 [`ResizeObserverSize`](global-resizeobserversize) 对象组成的数组，包含受观察元素新的内容盒尺寸（不含边框和内边距）。在 React Native 中，此数组始终只包含一个值。

### `contentRect`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentRect)。

一个 `DOMRectReadOnly` 对象，表示受观察元素新的内容盒。它的 `x` 和 `y` 值分别是元素的左内边距和上内边距。

### `devicePixelContentBoxSize`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/devicePixelContentBoxSize)。

由 [`ResizeObserverSize`](global-resizeobserversize) 对象组成的数组，包含以设备像素为单位的受观察元素新的内容盒尺寸。各值会四舍五入到最接近的整数。在 React Native 中，此数组始终只包含一个值。

### `target`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/target)。

尺寸发生变化的[元素](element-nodes)。
