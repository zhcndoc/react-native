---
id: flushsync
title: flushSync 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

:::warning

`flushSync` 并不常用，还可能影响应用性能。请尽可能让 React 自行调度更新。

:::

`flushSync` 可以强制 React 同步应用回调中的更新。它的行为与 [`react-dom` 中的 `flushSync`](https://react.dev/reference/react-dom/flushSync) 相同。

```tsx
flushSync(callback);
```

---

## 用法

### 更新后立即读取布局

React 通常会批量收集状态更新，稍后再处理。大多数情况下，这正是你需要的行为。有时你需要立即提交更新结果，例如：

- 需要同步读取更新后视图的布局，例如通过 [`getBoundingClientRect()`](element-nodes)。
- 在 [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) 回调中响应尺寸变化，并且必须在尺寸变化的同一帧显示更新结果，以免用户看到中间状态。
- 集成的原生 API 要求在回调返回时 UI 已更新完毕。

将更新包裹在 `flushSync` 中，React 就会在调用返回前提交更新：

```tsx
import {useRef, useState} from 'react';
import {Button, View, flushSync} from 'react-native';

function ExpandablePanel({children, onExpand}) {
  const ref = useRef(null);
  const [isExpanded, setIsExpanded] = useState(false);

  function handlePress() {
    flushSync(() => {
      setIsExpanded(true);
    });
    // The panel is already expanded here, so this reads its new size.
    onExpand(ref.current.getBoundingClientRect());
  }

  return (
    <View ref={ref}>
      <Button title="Expand" onPress={handlePress} />
      {isExpanded ? children : null}
    </View>
  );
}
```

### 响应尺寸变化来更新 UI

`ResizeObserver` 会在布局计算完成之后、UI 更新到屏幕之前调用回调。回调中调度的更新通常会在后续帧中应用，因此用户会短暂地看到以新尺寸显示的旧 UI。将这些更新包裹在 `flushSync` 中，就能在尺寸变化的同一帧显示更新结果：

```tsx
import {useEffect, useRef, useState} from 'react';
import {View, flushSync} from 'react-native';

function ResponsiveRow({children}) {
  const ref = useRef(null);
  const [isCompact, setIsCompact] = useState(false);

  useEffect(() => {
    const observer = new ResizeObserver(entries => {
      const {width} = entries[0].contentRect;
      flushSync(() => {
        setIsCompact(width < 400);
      });
    });
    observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return (
    <View
      ref={ref}
      style={{flexDirection: isCompact ? 'column' : 'row'}}>
      {children}
    </View>
  );
}
```

---

## 参考

### `flushSync(callback?)`

调用 `flushSync` 可以强制 React 处理所有待处理的工作并同步更新 UI。

```tsx
flushSync(() => {
  setSomething(123);
});
```

#### 参数

**`callback`**（可选）

一个函数。React 会立即调用它，并同步处理它所调度的所有更新。React 还会处理其他待处理的同步工作，例如在 `onPress` 等离散事件处理函数中调度的更新。

如果不传入回调，React 只会处理待处理的同步工作。

#### 返回值

`callback` 的返回值，如果未传入回调，则为 `undefined`。

#### 注意事项

- `flushSync` 可能会显著降低性能。请谨慎使用。
- 即使在 [`startTransition`](https://react.dev/reference/react/startTransition) 中调用 `flushSync`，其内部的更新也始终使用最高优先级。`flushSync` 返回后调度的更新会保留原有优先级。
- 如果在 React 已经开始渲染或提交时调用 `flushSync`（例如在组件函数体、`useLayoutEffect` 或 `useEffect` 中调用），React 就无法同步应用更新。在开发环境中，它会记录错误，并改在当前渲染结束后应用这些更新。
- `flushSync` 可能会强制仍在等待的 [Suspense](https://react.dev/reference/react/Suspense) 边界显示后备内容。
- `flushSync` 仅对 React Native 渲染器生效。同一 JavaScript 环境中其他 React 根节点的更新不受影响，例如测试中用 `react-test-renderer` 创建的根节点。在测试中请改用 [`act`](https://react.dev/reference/react/act)。
