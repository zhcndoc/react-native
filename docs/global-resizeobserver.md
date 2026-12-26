---
id: global-resizeobserver
title: ResizeObserver 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

Web 规范定义的全局 [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) 接口。它会报告元素内容盒或边框盒的尺寸变化。

与 `onLayout` 属性不同，`ResizeObserver` 允许你从渲染组件的外部观察任意[元素](element-nodes)，选择要观察的盒子，并使用同一个观察器观察多个元素。

通知会在引起布局变化的任务及其微任务完成后异步送达。回调在该布局变化绘制到屏幕之前运行。

```tsx
function MyComponent() {
  const ref = useRef(null);

  useEffect(() => {
    const element = ref.current;
    if (element == null) {
      return;
    }

    const observer = new ResizeObserver(entries => {
      for (const entry of entries) {
        const {inlineSize, blockSize} = entry.borderBoxSize[0];
        console.log(`New size: ${inlineSize}x${blockSize}`);
      }
    });

    observer.observe(element, {box: 'border-box'});

    return () => observer.disconnect();
  }, []);

  return <View ref={ref} />;
}
```

---

# 参考

## 构造函数

### `ResizeObserver()`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/ResizeObserver)。

创建一个新的 `ResizeObserver` 对象。当任一受观察元素的尺寸发生变化时，它就会执行指定的回调函数。

```ts
new ResizeObserver(callback);
```

#### 参数

**`callback`**

当受观察元素的尺寸发生变化时调用的函数。开始观察每个元素时，也会用它的初始尺寸调用此函数。当受观察元素被移除或被 `display: 'none'` 隐藏时，则会以尺寸 0 调用它。回调接收两个参数：

- `entries`：由 [`ResizeObserverEntry`](global-resizeobserverentry) 对象组成的数组，尺寸发生变化的每个受观察元素各对应一个对象。
- `observer`：调用此回调的 `ResizeObserver` 实例。

## 实例方法

### `disconnect()`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/disconnect)。

让 `ResizeObserver` 对象停止观察所有目标。

### `observe()`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/observe)。

让 `ResizeObserver` 开始观察目标[元素](element-nodes)。

```ts
observe(target, options?)
```

对同一目标使用相同的 `box` 选项再次调用 `observe()` 不会产生任何效果。使用不同的 `box` 选项调用时，会替换之前的观察设置。

#### 参数

**`target`**

要观察的[元素](element-nodes)。

**`options`**（可选）

一个可选对象，包含以下属性：

| 名称 | 类型 | 描述 |
| ----- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `box` | string | 要观察哪种盒模型的变化。可选值为 `"content-box"`、`"border-box"` 和 `"device-pixel-content-box"`。未指定时默认为 `"content-box"`。 |

### `unobserve()`

请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/unobserve)。

让 `ResizeObserver` 停止观察指定的目标元素。
