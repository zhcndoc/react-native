---
id: appstate
title: AppState
---

`AppState` 可以告诉您应用是在前台还是后台，并在状态变化时通知您。

在处理推送通知时，`AppState` 常用于确定意图和适当的行为。

<a id="app-states"></a>

### 应用状态

- `active` - 应用正在前台运行。
- `background` - 应用正在后台运行。用户此时可能处于以下任一情况：
  - 在其他应用中
  - 在主屏幕上
  - <div className="label android">Android</div> 位于另一个 `Activity` 中，包括自动填充凭据选择器等临时系统 Activity（即使是由你的应用或系统启动的）
- <div className="label ios">iOS</div> `inactive` - 从前台切换到后台或从后台切换到前台时，以及在进入多任务视图、打开通知中心或收到来电等非活跃时段，应用会处于此状态。
- <div className="label ios">iOS</div> `extension` - 应用正在扩展环境中运行。
- <div className="label ios">iOS</div> `unknown` - 当前应用状态尚不可用。

详情请参阅 [Apple 文档](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle)和 [Android 文档](https://developer.android.com/guide/components/activities/activity-lifecycle)。

## 用法

要查看当前状态，您可以检查 `AppState.currentState`，它将保持最新。

:::info
如果您使用的是旧架构，`currentState` 在启动时将为 `null`，直到从原生端异步检索到它。
:::

```SnackPlayer name=AppState%20Example
import {useRef, useState, useEffect} from 'react';
import {AppState, StyleSheet, Text} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const AppStateExample = () => {
  const appState = useRef(AppState.currentState);
  const [appStateVisible, setAppStateVisible] = useState(appState.current);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', nextAppState => {
      if (
        appState.current?.match(/inactive|background/) &&
        nextAppState === 'active'
      ) {
        console.log('应用已进入前台！');
      }

      appState.current = nextAppState;
      setAppStateVisible(appState.current);
      console.log('AppState', appState.current);
    });

    return () => {
      subscription.remove();
    };
  }, []);

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text>当前状态是：{appStateVisible}</Text>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default AppStateExample;
```

此示例似乎只会显示 "当前状态是：active"，因为应用仅在 `active` 状态下对用户可见。如果您想实验代码，我们建议使用您自己的设备而不是嵌入式预览。

### Hook

`useAppState` Hook 会返回当前应用状态，并订阅状态变化。状态发生变化时，调用此 Hook 的组件会重新渲染。

```tsx title="useAppState Hook Example"
import {useAppState, Text} from 'react-native';

const AppStateHookExample = () => {
  const appState = useAppState();
  return <Text>Current state is: {appState}</Text>;
};

export default AppStateHookExample;
```

此 Hook 返回一个[应用状态值](#app-states)。在 `AppState` 报告可识别的状态之前，它会一直返回 `unknown`。

---

# 参考

<a id="events"></a>

## 事件

### `change`

当应用状态发生变化时会收到此事件。监听器将以 [当前应用状态值](appstate#app-states) 之一被调用。

### `memoryWarning` <div className="label ios">iOS</div>

当应用收到操作系统的内存警告时触发。

### `focus` <div className="label android">Android</div>

当应用获得焦点时收到（用户正在与应用交互）。

### `blur` <div className="label android">Android</div>

当用户未积极与应用交互时收到。在用户拉下 [通知抽屉](https://developer.android.com/guide/topics/ui/notifiers/notifications#bar-and-drawer) 的情况下很有用。`AppState` 不会改变，但 `blur` 事件会被触发。

## 方法

### `addEventListener()`

```tsx
static addEventListener(
  type: AppStateEvent,
  listener: (state: AppStateStatus) => void,
): EventSubscription;
```

设置一个函数，每当 AppState 上发生指定的事件类型时该函数将被调用。`eventType` 的有效值 [上文已列出](#events)。返回 `EventSubscription`。

## 属性

### `currentState`

```tsx
static currentState: AppStateStatus;
```

### `isAvailable`

```tsx
static isAvailable: boolean;
```
