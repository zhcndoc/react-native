---
id: pressable
title: Pressable
---

import RNRepoLink from '@site/core/RNRepoLink';

Pressable 是一个核心组件包装器，可检测其任意已定义子元素上的各种按压交互阶段。

```tsx
<Pressable onPress={onPressFunction}>
  <Text>我可以被按下！</Text>
</Pressable>
```

## 工作原理

在被 `Pressable` 包裹的元素上：

- [`onPressIn`](#onpressin) 会在按压被激活时调用。

  :::note
  位于 `ScrollView` 内的 `Pressable` 会等待 130 毫秒再调用 `onPressIn`。这让滚动视图有时间在出现按压反馈之前接管触摸事件。`ScrollView` 外部没有此延迟。
  :::

- [`onPressOut`](#onpressout) 会在按压手势失效时调用。

在按下 [`onPressIn`](#onpressin) 之后，会发生以下两种情况之一：

1. 用户移开手指，触发 [`onPressOut`](#onpressout)，随后触发 [`onPress`](#onpress)。
2. 如果用户在松开前持续按住超过 500 毫秒，则会触发 [`onLongPress`](#onlongpress)。（在他们移开手指时，[`onPressOut`](#onpressout) 仍然会触发。）

<img src="/docs/assets/d_pressable_pressing.svg" width="1000" alt="按压事件顺序示意图。" />

手指并不是最精确的工具，用户常常会不小心点到错误的元素，或者错过激活区域。为了解决这个问题，`Pressable` 提供了可选的 `HitRect`，你可以用它来定义触摸在距离包装元素多远的位置内仍可被识别。按压可以从 `HitRect` 内的任意位置开始。

`PressRect` 允许按压在超出元素及其 `HitRect` 的范围内移动，同时仍保持激活状态并具备触发“按压”的资格——可以把它想象成，你的手指正缓慢地从一个正在按下的按钮上滑开。

:::note
触摸区域永远不会超出父视图边界，并且当一次触摸同时命中两个重叠视图时，兄弟视图的 Z-index 始终具有优先级。
:::

<figure>
  <img src="/docs/assets/d_pressable_anatomy.svg" width="1000" alt="HitRect 和 PressRect 及其工作方式示意图。" />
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
            <Text style={styles.text}>{pressed ? 'Pressed!' : 'Press Me'}</Text>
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

## 替换 Touchable 组件

使用 `Pressable` 替换已弃用的 Touchable 组件。以下示例展示了常见的等效写法，请根据应用的需要调整样式和交互反馈。

### `TouchableOpacity`

根据 `pressed` 状态设置不透明度：

```tsx
<Pressable
  onPress={onPress}
  style={({pressed}) => [
    styles.button,
    {backgroundColor: '#61DAFB', opacity: pressed ? 0.2 : 1},
  ]}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableHighlight`

按下时改变背景色，营造底衬效果：

```tsx
<Pressable
  onPress={onPress}
  style={({pressed}) => [
    styles.button,
    {backgroundColor: pressed ? '#087EA4' : '#61DAFB'},
  ]}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableNativeFeedback`

在 Android 上使用 `android_ripple` 显示涟漪效果：

```tsx
<Pressable
  onPress={onPress}
  android_ripple={{color: '#61DAFB'}}
  style={styles.button}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableWithoutFeedback`

如果不需要视觉反馈，请使用 `Pressable`，无需设置按下时的样式：

```tsx
<Pressable onPress={onPress}>
  <Text>Press me</Text>
</Pressable>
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

如果为 true，则按下时不会播放 Android 系统音效。

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `android_ripple` <div className="label android">Android</div>

启用 Android ripple 效果并配置其属性。`color` 字段既接受普通颜色值，也接受 [`PlatformColor`](platformcolor) 值，因此你可以引用诸如 `?attr/colorAccent` 之类的主题属性。当使用 `PlatformColor` 时，如果系统配置发生变化（例如在浅色和深色模式之间切换），ripple 会自动更新。

| Type                                   |
| -------------------------------------- |
| [RippleConfig](pressable#rippleconfig) |

### `children`

要么是子元素，要么是一个接收布尔值的函数，该布尔值表示组件当前是否处于按下状态。

| Type                     |
| ------------------------ |
| [React Node](react-node) |

### `delayLongPress`

从 `onPressIn` 开始到调用 `onLongPress` 之间的持续时间（毫秒）。

| Type   | Default |
| ------ | ------- |
| number | `500`   |

### `disabled`

是否禁用按压行为。

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `hitSlop`

设置元素外部可检测到按压的额外距离。

| Type                   |
| ---------------------- |
| [Rect](rect) or number |

### `onHoverIn`

在 hover 被激活时调用，以提供视觉反馈。

| Type                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onHoverOut`

在 hover 被取消激活时调用，以撤销视觉反馈。

| Type                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onLongPress`

如果 `onPressIn` 之后经过的时间超过 500 毫秒，则调用。此时间段可以通过 [`delayLongPress`](#delaylongpress) 自定义。

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPress`

在 `onPressOut` 之后调用。

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressIn`

当触摸刚接触时立即调用，在 `onPressOut` 和 `onPress` 之前。

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressMove`

当按压位置移动时调用。

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressOut`

当触摸释放时调用。

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `pressRetentionOffset`

在该视图外部，触摸在触发 `onPressOut` 之前仍被视为按压的额外距离。

| Type                   | Default                                      |
| ---------------------- | -------------------------------------------- |
| [Rect](rect) or number | `{bottom: 30, left: 20, right: 20, top: 20}` |

### `style`

要么是视图样式，要么是一个接收布尔值的函数，该布尔值表示组件当前是否处于按下状态，并返回视图样式。

| Type                                                                                            |
| ----------------------------------------------------------------------------------------------- |
| [View Style](view-style-props) or `md ({ pressed: boolean }) => [View Style](view-style-props)` |

### `testOnly_pressed`

仅用于文档或测试（例如快照测试）。

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `unstable_pressDelay`

从按下到调用 `onPressIn` 之前的等待时间（毫秒）。启用滚动视图按压延迟时，此属性会覆盖 `ScrollView` 内 `Pressable` 默认的 130 毫秒延迟。将其设为 `0` 可恢复之前的默认行为。

| Type   |
| ------ |
| number |

## 类型定义

### RippleConfig

`android_ripple` 属性的 ripple 效果配置。

| Type   |
| ------ |
| object |

**Properties:**

| 名称 | 类型 | 描述 |
| ---------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| color | [颜色](colors)或 [PlatformColor](platformcolor) | 定义涟漪效果的颜色。 |
| borderless | boolean | 定义涟漪效果是否无边框。 |
| radius | number | 定义涟漪效果的半径。 |
| foreground | boolean | 设为 true 可将涟漪效果放在视图的前景而非背景中。如果某个子视图有自己的背景，或者你正在显示图片，又不想让它们遮挡涟漪，此选项就很有用。 |
| alpha | number | 控制涟漪的不透明度。接受 `0.0`（完全透明）到 `1.0`（完全不透明）之间的值。该值会叠加到颜色已有的 alpha 值上。 |

### PressabilityConfig

[`usePressability`](#usepressability) Hook 的配置。

| Type   |
| ------ |
| object |

**Properties:**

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
