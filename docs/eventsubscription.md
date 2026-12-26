---
id: eventsubscription
title: EventSubscription 对象类型
---

注册事件监听器的方法（例如 [`AppState.addEventListener()`](appstate#addeventlistener)）会返回一个 `EventSubscription` 对象，代表注册的那个监听器。请保留此对象，并在不再需要监听器时调用它的 [`remove()`](#remove) 方法。

返回 `EventSubscription` 的 API 没有 `removeEventListener()` 方法。请改为调用订阅对象的 `remove()`。

## 示例

在 Effect 中订阅，并在清理函数中移除订阅。这样，监听器会在组件卸载时停止工作。

```tsx
useEffect(() => {
  const subscription = AppState.addEventListener(
    'change',
    nextAppState => {
      console.log('AppState', nextAppState);
    },
  );

  return () => {
    subscription.remove();
  };
}, []);
```

## 方法

### `remove()`

```tsx
remove(): void;
```

移除创建此订阅时所对应的监听器。之后发出的事件将不再调用该监听器。再次调用 `remove()` 不会产生任何效果。

## 使用此类型的 API

- [`AccessibilityInfo`](accessibilityinfo#addeventlistener)
- [`Appearance`](appearance#addchangelistener)
- [`AppState`](appstate#addeventlistener)
- [`BackHandler`](backhandler#addeventlistener)
- [`Dimensions`](dimensions#addeventlistener)
- [`Keyboard`](keyboard#addlistener)
- [`Linking`](linking#addeventlistener)
- [`CodegenTypes.EventEmitter`](the-new-architecture/native-modules-custom-events)
