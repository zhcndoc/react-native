---
id: dimensions
title: 尺寸
---

:::info
[`useWindowDimensions`](usewindowdimensions) 是 React 组件更推荐的 API。与 `Dimensions` 不同，它会随着窗口尺寸变化而更新。这与 React 的范式非常契合。
:::

```tsx
import {Dimensions} from 'react-native';
```

你可以使用以下代码获取应用窗口的宽度和高度：

```tsx
const windowWidth = Dimensions.get('window').width;
const windowHeight = Dimensions.get('window').height;
```

:::note
虽然尺寸会立即可用，但它们可能会变化（例如由于设备旋转、折叠设备等），因此任何依赖这些常量的渲染逻辑或样式都应尽量在每次渲染时调用这个函数，而不是缓存其值（例如使用内联样式，而不是在 `StyleSheet` 中设置值）。
:::

如果你的目标设备是折叠设备，或者屏幕尺寸或应用窗口尺寸可能变化的设备，你可以像下面的示例一样，使用 Dimensions 模块中可用的事件监听器。

## 示例

```SnackPlayer name=Dimensions%20Example&ext=tsx
import {useState, useEffect} from 'react';
import {
  StyleSheet,
  Text,
  Dimensions,
  type DimensionsPayload,
} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const windowDimensions = Dimensions.get('window');
const screenDimensions = Dimensions.get('screen');

const App = () => {
  const [dimensions, setDimensions] = useState({
    window: windowDimensions,
    screen: screenDimensions,
  });

  useEffect(() => {
    const subscription = Dimensions.addEventListener(
      'change',
      ({window, screen}: DimensionsPayload) => {
        if (window && screen) {
          setDimensions({window, screen});
        }
      },
    );
    return () => subscription?.remove();
  });

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text style={styles.header}>窗口尺寸</Text>
        {Object.entries(dimensions.window).map(([key, value]) => (
          <Text>
            {key} - {value}
          </Text>
        ))}
        <Text style={styles.header}>屏幕尺寸</Text>
        {Object.entries(dimensions.screen).map(([key, value]) => (
          <Text>
            {key} - {value}
          </Text>
        ))}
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
  header: {
    fontSize: 16,
    marginVertical: 10,
  },
});

export default App;
```

# 参考

## 方法

### `addEventListener()`

```tsx
static addEventListener(
  type: 'change',
  handler: ({
    window,
    screen,
  }: DimensionsPayload) => void,
): EventSubscription;
```

添加事件处理函数。返回一个 [`EventSubscription`](eventsubscription)。支持以下事件：

- `change`：当 `Dimensions` 对象中的某个属性发生变化时触发。事件处理器的参数是一个 [`DimensionsPayload`](#dimensionspayload) 对象。

---

### `get()`

```tsx
static get(dim: string): DisplayMetrics | DisplayMetricsAndroid;
```

在调用 `runApplication` 之前就会设置初始尺寸，因此它们应该在任何其他 require 运行之前可用，但之后可能会更新。

示例：`const {height, width} = Dimensions.get('window');`

**参数：**

| 名称                                                           | 类型   | 描述                                          |
| -------------------------------------------------------------- | ------ | --------------------------------------------- |
| dim <div className="label basic required two-lines">必填</div> | string | 调用 `set` 时定义的尺寸名称。返回该尺寸的值。 |

:::note
对于 Android，`window` 尺寸会减去状态栏（如果不是半透明）和底部导航栏的大小。
:::

## 类型定义

### DimensionsPayload

**属性：**

| 名称                 | 类型                                                      | 描述                     |
| -------------------- | --------------------------------------------------------- | ------------------------ |
| window               | [DisplayMetrics](dimensions#displaymetrics)               | 可见应用窗口的尺寸。     |
| screen               | [DisplayMetrics](dimensions#displaymetrics)               | 设备屏幕的尺寸。         |
| windowPhysicalPixels | [DisplayMetricsAndroid](dimensions#displaymetricsandroid) | Android 窗口的物理像素。 |
| screenPhysicalPixels | [DisplayMetricsAndroid](dimensions#displaymetricsandroid) | Android 屏幕的物理像素。 |

### DisplayMetrics

| 类型   |
| ------ |
| object |

**属性：**

| 名称      | 类型   |
| --------- | ------ |
| width     | number |
| height    | number |
| scale     | number |
| fontScale | number |

### DisplayMetricsAndroid

`DisplayMetricsAndroid` 包含所有 [`DisplayMetrics`](dimensions#displaymetrics) 属性，以及以下属性：

| 名称       | 类型   |
| ---------- | ------ |
| densityDpi | number |
