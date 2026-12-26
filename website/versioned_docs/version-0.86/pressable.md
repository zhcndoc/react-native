---
id: pressable
title: Pressable
---

import RNRepoLink from '@site/core/RNRepoLink';

Pressable 是一个 Core Component 包装器，可检测其任意已定义子元素上的各种按压交互阶段。

```tsx
<Pressable onPress={onPressFunction}>
  <Text>我可以被按压！</Text>
</Pressable>
```

## 工作原理

对于被 `Pressable` 包裹的元素：

- 在按压被激活时，会调用 [`onPressIn`](#onpressin)。
- 在按压手势被取消时，会调用 [`onPressOut`](#onpressout)。

在按下 [`onPressIn`](#onpressin) 之后，会发生以下两种情况之一：

1. 这个人会移开手指，触发 [`onPressOut`](#onpressout)，随后是 [`onPress`](#onpress)。
2. 如果这个人移开手指前按住超过 500 毫秒，则会触发 [`onLongPress`](#onlongpress)。（在移开手指时，[`onPressOut`](#onpressout) 仍然会触发。）

<img src="/docs/assets/d_pressable_pressing.svg" width="1000" alt="按压事件顺序示意图。" />

手指并不是最精确的工具，用户经常会不小心激活错误的元素，或者错过激活区域。为此，`Pressable` 提供了一个可选的 `HitRect`，你可以用它来定义触点距离包裹元素多远时仍可被识别。按压可以从 `HitRect` 内的任意位置开始。

`PressRect` 允许按压在保持激活状态并仍可被视为一次“按压”的同时，移动到元素及其 `HitRect` 之外——可以把它想象成手指从正在按下的按钮上缓慢滑开。

:::note
触摸区域绝不会超出父视图边界；如果一次触摸命中了两个重叠视图，则兄弟视图的 Z-index 始终优先。
:::

<figure>
  <img src="/docs/assets/d_pressable_anatomy.svg" width="1000" alt="HitRect 和 PressRect 以及它们工作方式的示意图。" />
  <figcaption>
    你可以使用 <code>hitSlop</code> 设置 <code>HitRect</code>，并使用 <code>pressRetentionOffset</code> 设置 <code>PressRect</code>。
  </figcaption>
</figure>

:::info
`Pressable` 使用 React Native 的 `Pressability` API。要直接为现有组件添加按压处理，而无需额外包裹 `Pressable`，请参阅 [`usePressability`](#usepressability)。有关 Pressability 状态机的更多信息，请参阅其
<RNRepoLink href="/packages/react-native/Libraries/Pressability/Pressability.js#L342">实现</RNRepoLink>。
:::

## 示例

```SnackPlayer name=Pressable
import {useState} from 'react';
import {Pressable, StyleSheet, Text, View} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const [timesPressed, setTimesPressed] = useState(0);

  let textLog = '';
  if (timesPressed > 1) {
    textLog = timesPressed + 'x onPress';
  } else if (timesPressed > 0) {
    textLog = 'onPress';
  }

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Pressable
          onPress={() => {
            setTimesPressed(current => current + 1);
          }}
          style={({pressed}) => [
            {
              backgroundColor: pressed ? 'rgb(210, 230, 255)' : 'white',
            },
            styles.wrapperCustom,
          ]}>
          {({pressed}) => (
            <Text style={styles.text}>{pressed ? '已按下！' : '按我'}</Text>
          )}
        </Pressable>
        <View style={styles.logBox}>
          <Text testID="pressable_press_console">{textLog}</Text>
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
  },
  text: {
    fontSize: 16,
  },
  wrapperCustom: {
    borderRadius: 8,
    padding: 6,
  },
  logBox: {
    padding: 20,
    margin: 10,
    borderWidth: StyleSheet.hairlineWidth,
    borderColor: '#f0f0f0',
    backgroundColor: '#f9f9f9',
  },
});

export default App;
```

## Hooks

### `usePressability`

使用 `usePressability` 可以直接为 `View` 等现有宿主组件添加按压处理，无需额外包裹 `Pressable`。大多数情况下，使用 `Pressable` 就足够了，但有时直接使用按压事件处理函数也很有用。

```tsx
import type {PropsWithChildren} from 'react';
import {usePressability, View} from 'react-native';

function CustomPressable({
  onPress,
  children,
}: PropsWithChildren<{onPress: () => void}>) {
  const eventHandlers = usePressability({onPress});
  return <View {...eventHandlers}>{children}</View>;
}
```

该 Hook 接受一个 [`PressabilityConfig`](pressable#pressabilityconfig)，并返回可展开到宿主组件上的 `PressabilityEventHandlers`。这两种类型均由 `react-native` 导出。

```tsx
usePressability(config?: PressabilityConfig | null): PressabilityEventHandlers | null;
```

传入 `null` 或 `undefined` 即可延迟初始化。此 Hook 在初始化之前返回 `null`。一旦完成初始化，它就会一直保持激活状态，直到组件卸载。

## 属性

### `android_disableSound` <div className="label android">Android</div>

如果为 true，则按下时不会播放 Android 系统声音。

| 类型    | 默认值 |
| ------- | ------- |
| boolean | `false` |

### `android_ripple` <div className="label android">Android</div>

启用 Android 涟漪效果并配置其属性。

| 类型                                   |
| -------------------------------------- |
| [RippleConfig](pressable#rippleconfig) |

### `children`

可以是子元素，也可以是一个接收布尔值的函数，该布尔值表示组件当前是否处于按下状态。

| 类型                     |
| ------------------------ |
| [React Node](react-node) |

### `unstable_pressDelay`

在按下后等待多长时间（毫秒）再调用 `onPressIn`。

| 类型   |
| ------ |
| number |

### `delayLongPress`

从 `onPressIn` 开始到调用 `onLongPress` 的持续时间（毫秒）。

| 类型   | 默认值 |
| ------ | ------- |
| number | `500`   |

### `disabled`

是否禁用按压行为。

| 类型    | 默认值 |
| ------- | ------- |
| boolean | `false` |

### `hitSlop`

设置元素外的附加距离，在该范围内也可检测到按压。

| 类型                   |
| ---------------------- |
| [Rect](rect) or number |

### `onHoverIn`

在悬停被激活时调用，以提供视觉反馈。

| 类型                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onHoverOut`

在悬停被取消时调用，以撤销视觉反馈。

| 类型                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onLongPress`

如果 `onPressIn` 之后的持续时间超过 500 毫秒，则调用。此时间段可通过 [`delayLongPress`](#delaylongpress) 自定义。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPress`

在 `onPressOut` 之后调用。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressIn`

在触摸接触时立即调用，早于 `onPressOut` 和 `onPress`。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressMove`

在按压位置移动时调用。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressOut`

在触摸释放时调用。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `pressRetentionOffset`

在触发 `onPressOut` 之前，视图外的额外距离在该范围内的触摸仍会被视为一次按压。

| 类型                   | 默认值                                      |
| ---------------------- | -------------------------------------------- |
| [Rect](rect) or number | `{bottom: 30, left: 20, right: 20, top: 20}` |

### `style`

可以是视图样式，也可以是一个接收布尔值的函数，该布尔值表示组件当前是否处于按下状态，并返回视图样式。

| 类型                                                                                            |
| ----------------------------------------------------------------------------------------------- |
| [View Style](view-style-props) or `md ({ pressed: boolean }) => [View Style](view-style-props)` |

### `testOnly_pressed`

仅用于文档或测试（例如快照测试）。

| 类型    | 默认值 |
| ------- | ------- |
| boolean | `false` |

## 类型定义

### RippleConfig

`android_ripple` 属性的涟漪效果配置。

| 类型   |
| ------ |
| object |

**属性：**

| 名称 | 类型 | 描述 |
| ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| color | [颜色](colors) | 定义涟漪效果的颜色。 |
| borderless | boolean | 定义涟漪效果是否无边框。 |
| radius | number | 定义涟漪效果的半径。 |
| foreground | boolean | 设为 true 可将涟漪效果放在视图的前景而非背景中。如果某个子视图有自己的背景，或者你正在显示图片，又不想让它们遮挡涟漪，此选项就很有用。 |

### PressabilityConfig

[`usePressability`](#usepressability) Hook 的配置。

| 类型                                   |
| ------ |
| object |

**属性：**

| 名称 | 类型 | 描述 |
| -------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------- |
| android_disableSound | boolean | 触发 `onPress` 时禁用 Android 系统提示音。 |
| blockNativeResponder | boolean | 按压期间阻止其他组件成为响应者。 |
| cancelable | boolean | 父级手势（例如滚动事件）能否中断按压。 |
| delayHoverIn | number | 从开始悬停到调用 `onHoverIn` 之前的等待时间。 |
| delayHoverOut | number | 从结束悬停到调用 `onHoverOut` 之前的等待时间。 |
| delayLongPress | number | 在 `delayPressIn` 之后还需持续按压多长时间才被视为长按。 |
| delayPressIn | number | 从按下到调用 `onPressIn` 之前的等待时间。 |
| delayPressOut | number | 从松开到调用 `onPressOut` 之前的等待时间。 |
| disabled | boolean | 是否禁用按压手势的初始化。 |
| hitSlop | [Rect](rect) 或 number | 元素外部可以开始按压的额外距离。 |
| minPressDuration | number | 调用 `onPressIn` 和 `onPressOut` 之间的最短时长。 |
| onBlur | `md (event: BlurEvent) => unknown` | 元素失去焦点后调用。 |
| onFocus | `md (event: FocusEvent) => unknown` | 元素获得焦点后调用。 |
| onHoverIn | `md (event: MouseEvent) => unknown` | 激活悬停时调用，用于提供视觉反馈。 |
| onHoverOut | `md (event: MouseEvent) => unknown` | 结束悬停时调用，用于撤销视觉反馈。 |
| onLongPress | `md (event: GestureResponderEvent) => unknown` | 触发长按手势时调用。 |
| onPress | `md (event: GestureResponderEvent) => unknown` | 触发按压手势时调用。 |
| onPressIn | `md (event: GestureResponderEvent) => unknown` | 激活按压时调用，用于提供视觉反馈。 |
| onPressMove | `md (event: GestureResponderEvent) => unknown` | 按压位置移动时调用。 |
| onPressOut | `md (event: GestureResponderEvent) => unknown` | 结束按压时调用，用于撤销视觉反馈。 |
| pressRectOffset | [Rect](rect) 或 number | 超出命中区域后仍可保持按压状态的额外距离。 |
